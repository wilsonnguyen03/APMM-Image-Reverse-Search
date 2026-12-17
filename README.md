# APMM Web Retrieval Module

Part of the **TruthLens** capstone project. Takes an input image and produces a structured cascade record showing every publicly findable instance of that image across the web, with a propagation tree suitable for downstream BiGCN analysis.

---

## What It Does

1. Hashes the input image (SHA-256), which becomes the root ID
2. Searches for the image across sources:
   - Google Vision and Google Lens (via SerpAPI): true reverse image search
   - Twitter/X, Instagram, Facebook, TikTok and Reddit (via Apify): keyword searches, not image searches
   - Results are de-duplicated and capped at 100 hits, with reserved slots per social platform
3. Crawls each hit with Playwright, saving the full HTML and a screenshot as evidence
4. Builds a cascade record: a JSON tree linking parent→child instances where a defensible propagation link exists
5. Runs a relevance filter on each crawled page using:
   - HTML text extraction (BeautifulSoup)
   - OCR on the screenshot (Tesseract)
   - Visual perceptual hash comparison (pHash) against the input image
6. Validates the cascade record against the schema expected by `graph_builder.py`
7. Enriches each item with geolocation (domain table, TLD fallback, then ip-api lookup)

---

## Live Example

**[Open the interactive example](https://wilsonnguyen03.github.io/APMM-Image-Reverse-Search/)** and click *Try the example*.

### Input image

The example crawls this image, an AI-generated illustration of Donald Trump in a Christ-like pose healing a sick man:

<img src="docs/example-input.png" alt="Example input image" width="260">

```
python src/main.py --image cases\trumpaipost.png --case-id example_001 --keywords trump AI generated --demo
```

(SHA-256 `bbac3f9a…035c305`, the root of the propagation tree.)

### Output

The report for that run (`--keywords trump AI generated`): a timeline of when the image appeared, a map of where, a per-platform breakdown, every page found, and the propagation tree. You can also drop in your own `cascade.json`. Everything stays in your browser.

![Example report](docs/screenshot.png)

The page is `docs/index.html` (a copy of `visualiser.html` with the example button) served by GitHub Pages.

---

## Setup

### 1. Install Python dependencies

A virtual environment is recommended:

```
python -m venv .venv
.venv\Scripts\Activate.ps1        # Windows PowerShell
pip install -r requirements.txt
```

### 2. Install Tesseract (for OCR)

Download the Windows installer from: https://github.com/UB-Mannheim/tesseract/wiki

Default install path (`C:\Program Files\Tesseract-OCR\tesseract.exe`) is detected automatically.

### 3. Install Playwright browser

```
playwright install chromium
```

### 4. Configure API keys

Copy `.env.example` to `.env` and fill in your keys. A source with no key is skipped, so you can start with just one.

```
SERPAPI_KEY=your_serpapi_key
IMGBB_API_KEY=your_imgbb_key
GOOGLE_VISION_KEY=your_google_vision_key
APIFY_TOKEN=your_apify_token
```

- **SerpAPI**: free trial at serpapi.com (100 searches). Powers Google Lens reverse image search.
- **imgbb**: free at imgbb.com/api. Hosts the input image temporarily so SerpAPI can access it.
- **Google Vision**: Google Cloud API key for web detection.
- **Apify**: token from apify.com. Powers the Twitter/X, Instagram, Facebook, TikTok and Reddit searches.

### 5. Verify setup

```
python test_local.py
```

All 5 tests should pass before running the real pipeline.

---

## Usage

```
python src/main.py --image path/to/image.jpg --case-id case_001 --keywords trump AI deepfake --demo
```

| Argument | Required | Description |
|---|---|---|
| `--image` | Yes | Path to the input image (JPG, PNG, AVIF, etc.) |
| `--case-id` | Yes | Unique identifier for this run (e.g. `case_001`) |
| `--keywords` | No | Space-separated terms for relevance filtering. Also used as the query for the social searches (default `misinformation`) |
| `--since` / `--until` | No | `YYYY-MM-DD` date window, applied to Twitter/X and Reddit only. `--since` alone searches the 14 days after it, to surface the earliest posts |
| `--demo` | No | Print a formatted report in the terminal |
| `--cases-dir` | No | Base output directory (default: `cases/`) |

### Example

```
python src/main.py --image "cases\trump_ai.jpg" --case-id trump_001 --keywords trump AI jesus image generated --demo
```

---

## Output Files

Every run produces a case folder at `cases/<case-id>/`:

```
cases/
└── case_001/
    ├── cascade.json          ← main output — feeds into graph_builder.py
    └── snapshots/
        ├── item_000/
        │   ├── screenshot.png   ← full-page screenshot of the hit
        │   └── page.html        ← raw HTML of the hit
        ├── item_001/
        │   ├── screenshot.png
        │   └── page.html
        └── ...
```

### cascade.json schema

```json
{
  "root_id": "sha256:<hash>",
  "items": [
    {
      "id": "sha256:<hash>",
      "url": null,
      "image_sha256": "<hash>",
      ...
    },
    {
      "id": "item_000",
      "url": "https://...",
      "domain": "nbcnews.com",
      "publisher": "NBC News",
      "timestamp": "2026-04-13T...",
      "matched_image_url": "https://...",
      "match_type": "exact",
      "snapshot_path": "cases/case_001/snapshots/item_000",
      "source_platform": "google_lens",
      "relevant": true,
      "relevance_score": 0.93,
      "relevance_reasons": ["keyword 'trump' found 4x", "keyword 'AI' found 2x"],
      "image_match": false,
      "image_match_type": "no_match",
      "image_match_distance": 26,
      "images_checked": 6
    }
  ],
  "edges": [
    ["sha256:<hash>", "item_000"],
    ["sha256:<hash>", "item_002"],
    ["item_002", "item_003"]
  ],
  "filter_summary": {
    "keywords": ["trump", "AI", "deepfake"],
    "threshold": 0.15,
    "total_items": 10,
    "relevant_items": 8,
    "filtered_items": 2,
    "image_matched": 2
  }
}
```

**Fields never set by this module** (filled downstream by the detection pipeline):
- `content_score`
- `crossmodal_score`
- `provenance_score`

---

## File Structure

```
├── .env.example            ← template for API keys
├── requirements.txt
├── test_local.py           ← offline sanity tests (no keys or network)
├── visualiser.html         ← standalone report viewer (drop in a cascade.json)
├── docs/                   ← GitHub Pages live example
├── Dockerfile / docker-compose.yml
│
└── src/
    ├── main.py             ← pipeline entrypoint
    ├── retrieval.py        ← Google Vision/Lens + Apify social searches
    ├── crawler.py          ← Playwright page crawling + snapshots
    ├── cascade.py          ← builds the cascade JSON
    ├── relevance_filter.py ← text relevance scoring (HTML + OCR)
    ├── image_matcher.py    ← perceptual hash image comparison
    ├── validator.py        ← validates cascade before output
    ├── geo_enricher.py     ← per-item geolocation
    └── utils.py            ← SHA-256, logging, path helpers
```

---

## Source Coverage and Limitations

### Active sources

| Source | Via | Type |
|---|---|---|
| Google Vision | Google Cloud API | Reverse image search |
| Google Lens | SerpAPI (+ imgbb hosting) | Reverse image search |
| Twitter / X | Apify (`apidojo/tweet-scraper`) | Keyword search |
| Instagram, Facebook, TikTok, Reddit | Apify | Keyword search |

**The social searches are not reverse image search.** They query by text (the `--keywords`), so they surface posts about the topic, and the pHash check on each crawled page then tells you whether the image itself is there. Google results win when a URL appears in both. Apify and SerpAPI usage is billed per run.

### Sources Evaluated and Rejected

| Source | Reason rejected |
|---|---|
| **4chan** | No reverse image matching. Returns random recent posts regardless of image content. |
| **Zenserp** | Google Image Search by filename/keyword rather than true reverse image search. Results were poor quality. |
| **Reddit (official API)** | Requires moderator status / special approval. Reddit is covered through Apify instead. |

### Gaps

- **WhatsApp / Telegram / closed groups:** not possible, no public API for image search.
- **Social coverage depends on keywords.** Choose keywords that match how the image is discussed.
- **Private or login-walled posts** can't be crawled.

### Relevance Filtering Limitations

- Paywalled pages (Reuters, Washington Post) often return near-zero text — filtered out even when relevant
- Instagram and YouTube extract minimal text — scoring relies on image matching and URL signals
- OCR on screenshot adds coverage but Tesseract struggles with complex page layouts

---

## Downstream Integration

The `cascade.json` output is consumed by `graph_builder.py` at `/src/propagation/graph_builder.py` in the main TruthLens repo. That file converts the cascade record into a PyG Data object for BiGCN.

Validation check before handing off:
```python
from src.propagation.graph_builder import build_graph
record = json.load(open("cases/case_001/cascade.json"))
data = build_graph(record)
assert data is not None
assert record["root_id"] in [item["id"] for item in record["items"]]
```

---

## Licences

All dependencies use Apache 2.0, MIT, or BSD licences, in compliance with the AEA Ignite grant constraint.
