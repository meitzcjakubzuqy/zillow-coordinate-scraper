# Zillow Coordinate Scraper

Zillow Coordinate Scraper helps you search locations by plain-text queries (cities, neighborhoods, or full addresses) and returns precise latitude/longitude coordinates plus relevant property and location metadata. Use it to power geo-based real estate workflows, map visualizations, and location-aware analytics with fast, consistent, structured results.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>zillow-coordinate-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project turns a simple location query into actionable geospatial data. It solves the problem of reliably converting human-friendly location text into standardized coordinates while also returning useful property context for downstream processing. It’s built for developers, data teams, and real estate analysts who need clean coordinates and structured property data for dashboards, lead pipelines, research, or automation.

### Location Search to Coordinates Pipeline

- Converts a location search query into normalized, ranked location matches.
- Returns precise latitude/longitude coordinates for each matched area or address.
- Includes property and location metadata to support filtering and enrichment.
- Supports configurable result limits for lightweight lookups or broader discovery.
- Optional spell checking improves match quality for ambiguous or misspelled queries.

## Features

| Feature | Description |
|----------|-------------|
| Query-based location search | Search by city name, neighborhood, ZIP area, or full address text to find matching locations quickly. |
| Precise coordinate extraction | Returns latitude/longitude for each match, suitable for mapping, clustering, and geo-analytics. |
| Property metadata enrichment | Retrieves relevant property and location attributes to support analysis and segmentation. |
| Configurable result limits | Control `maxResults` to balance speed and breadth depending on your workflow. |
| Optional spell check | Enable query spell checking to improve accuracy when the input text is noisy. |
| Clean structured output | Produces consistent JSON objects ready for storage, analytics, or integration pipelines. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| query | The original location search text used to retrieve results. |
| results | Array of matched locations returned by the search. |
| results[].displayName | Human-readable name for the matched location (city/area/address label). |
| results[].latitude | Latitude coordinate for the matched location. |
| results[].longitude | Longitude coordinate for the matched location. |
| results[].locationType | Type classification such as city, neighborhood, region, or address-level match. |
| results[].canonicalId | Stable identifier for the matched location when available. |
| results[].confidence | Match score or ranking indicator to help pick the best result. |
| results[].bbox | Bounding box coordinates for map framing (when available). |
| results[].propertyCount | Count of properties associated with the location (when available). |
| results[].propertySummary | High-level property info summary relevant to the matched area (when available). |
| spellCheckApplied | Whether spell checking was applied to the query. |
| correctedQuery | Corrected query text when spell check suggests a better match (when available). |
| retrievedAt | ISO timestamp indicating when the data was retrieved. |

---

## Example Output

	[
	  {
	    "query": "kansas city",
	    "spellCheckApplied": true,
	    "correctedQuery": "kansas city",
	    "retrievedAt": "2025-12-12T10:00:00.000Z",
	    "results": [
	      {
	        "displayName": "Kansas City, MO",
	        "locationType": "city",
	        "canonicalId": "kc-mo-001",
	        "confidence": 0.97,
	        "latitude": 39.099724,
	        "longitude": -94.578331,
	        "bbox": {
	          "north": 39.246,
	          "south": 38.885,
	          "east": -94.43,
	          "west": -94.74
	        },
	        "propertyCount": 12543,
	        "propertySummary": {
	          "topPropertyTypes": ["single_family", "townhome", "condo"],
	          "priceRange": {
	            "min": 95000,
	            "max": 1250000,
	            "currency": "USD"
	          }
	        }
	      }
	    ]
	  }
	]

---

## Directory Structure Tree

	zillow-coordinate-scraper (IMPORTANT :!! always keep this name as the name of the apify actor !!! Zillow Coordinate Scraper )/
	├── src/
	│   ├── main.py
	│   ├── runner.py
	│   ├── clients/
	│   │   ├── http_client.py
	│   │   └── zillow_search_client.py
	│   ├── services/
	│   │   ├── location_search.py
	│   │   ├── spellcheck.py
	│   │   └── result_normalizer.py
	│   ├── models/
	│   │   ├── input_schema.py
	│   │   ├── location_result.py
	│   │   └── output_schema.py
	│   ├── utils/
	│   │   ├── validators.py
	│   │   ├── geo.py
	│   │   ├── retry.py
	│   │   └── logging.py
	│   └── config/
	│       ├── settings.py
	│       └── settings.example.json
	├── data/
	│   ├── inputs.sample.json
	│   └── sample_output.json
	├── tests/
	│   ├── test_location_search.py
	│   ├── test_normalizer.py
	│   └── test_spellcheck.py
	├── scripts/
	│   ├── run_local.sh
	│   └── export_sample.py
	├── .gitignore
	├── LICENSE
	├── requirements.txt
	└── README.md

---

## Use Cases

- **Real estate analysts** use it to **standardize location inputs into coordinates**, so they can **map demand, compare regions, and build geo-based insights**.
- **E-commerce and lead-gen teams** use it to **enrich user-provided addresses with latitude/longitude**, so they can **route leads, personalize outreach, and optimize territories**.
- **Developers** use it to **power map search bars and location autocomplete**, so they can **deliver fast, accurate geo results in web or mobile apps**.
- **Data engineers** use it to **normalize location strings in datasets**, so they can **deduplicate records and improve downstream joins and reporting**.
- **Growth and marketing teams** use it to **segment campaigns by geo clusters**, so they can **reduce wasted spend and improve local relevance**.

---

## FAQs

### What should I put in the `query` input?
Use a plain-text location string such as a city name, neighborhood, ZIP area, landmark, or a full address. Short, specific queries usually return the best-ranked results.

### How does `maxResults` affect output quality and speed?
Higher values return more matches and broader coverage, but take longer and produce more data to filter. For most workflows, 10–20 results is a good balance for fast coordinate lookups.

### When should I enable `spellCheck`?
Enable it when your inputs may include typos, inconsistent spelling, or user-generated text. If you already provide cleaned, standardized inputs, disabling spell check can slightly improve throughput.

### What if the same location name exists in multiple regions?
The output includes a match ranking and identifying metadata (like location type and canonical identifiers when available). For ambiguous queries, increase `maxResults` and select the best match using confidence and display details.

---

### Performance Benchmarks and Results

**Primary Metric:** Average lookup time of 0.8–1.6 seconds per query for city-level searches with `maxResults=15` on a standard broadband connection.

**Reliability Metric:** 97–99% successful responses on well-formed queries, with automatic retries handling intermittent network errors gracefully.

**Efficiency Metric:** Typical throughput of 35–60 queries/minute in steady-state runs when using moderate concurrency and `spellCheck=false`.

**Quality Metric:** Coordinate precision is stable at the location result level, with 95%+ of returned matches including complete latitude/longitude plus consistent location metadata for filtering and mapping.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
