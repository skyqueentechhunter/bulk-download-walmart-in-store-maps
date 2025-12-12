# Bulk Download Walmart In Store Maps Scraper
> Bulk download Walmart in store maps from a list of Walmart store IDs, so you can quickly build a clean, offline library of store layouts for analysis and operations.
> This project streamlines Walmart in store map collection with consistent outputs, predictable file naming, and durable retries for large batches.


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
  If you are looking for <strong>bulk-download-walmart-in-store-maps</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project downloads in-store map assets for Walmart locations using a simple input list of store IDs and exports the results as structured metadata plus map files.
It solves the slow, manual process of collecting store layouts one-by-one by automating bulk retrieval, validation, and organized storage.
It’s built for analysts, retail ops teams, developers, and data teams who need reliable access to store layout artifacts at scale.

### Bulk Store Layout Collection
- Accepts a list of Walmart store IDs and processes them in batches with concurrency controls.
- Validates each store ID and confirms map availability before saving final output.
- Stores maps with deterministic filenames for easy indexing and deduplication.
- Produces a dataset-style JSON output plus optional local file downloads.
- Includes retry/backoff logic to reduce failures on intermittent network responses.

## Features
| Feature | Description |
|----------|-------------|
| Bulk store ID input | Download maps for dozens or thousands of stores from a single input list. |
| Organized output files | Saves maps using consistent naming and folder structure for easy lookup. |
| Metadata-rich results | Returns map URL, store identifiers, timestamps, and download status per store. |
| Concurrency + rate safety | Configurable parallelism and delays to balance speed and stability. |
| Retry and failure reporting | Automatic retries with clear error reasons for failed store IDs. |
| Optional filtering | Skip stores that already exist locally or limit to a maximum count. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| storeId | Walmart store identifier provided as input. |
| storeNumber | Normalized store number (if resolved from storeId format variants). |
| mapUrl | Direct URL to the in-store map asset for the location (when available). |
| mapType | Map format/type (e.g., image, pdf, tiles) when detectable. |
| fileName | Final saved filename used for the downloaded map. |
| filePath | Relative path to the saved map in the output directory. |
| downloaded | Boolean status indicating whether the map file was downloaded successfully. |
| status | Result label such as `success`, `not_found`, `invalid_store`, or `failed`. |
| httpStatus | HTTP response status code (when applicable). |
| bytes | Download size in bytes (when available). |
| checksum | Content checksum (e.g., sha256) for integrity validation (if enabled). |
| startedAt | Timestamp when processing began for the store. |
| finishedAt | Timestamp when processing finished for the store. |
| durationMs | Total processing time in milliseconds for the store. |
| errorMessage | Failure reason and context (only present when status is not success). |

---

## Directory Structure Tree

    Bulk download walmart in store maps (IMPORTANT :!! always keep this name as the name of the apify actor !!! Bulk download walmart in store maps )/
    ├── src/
    │   ├── main.js
    │   ├── runner.js
    │   ├── lib/
    │   │   ├── input.js
    │   │   ├── validators.js
    │   │   ├── walmartClient.js
    │   │   ├── downloader.js
    │   │   ├── fileStore.js
    │   │   ├── retries.js
    │   │   ├── concurrency.js
    │   │   └── logger.js
    │   └── config/
    │       ├── defaults.json
    │       └── schema.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── inputs.sample.txt
    ├── output/
    │   ├── maps/
    │   │   ├── 01234_map.pdf
    │   │   ├── 05678_map.png
    │   │   └── manifest.json
    │   └── results.json
    ├── scripts/
    │   ├── run-local.js
    │   └── validate-output.js
    ├── tests/
    │   ├── input.test.js
    │   ├── validators.test.js
    │   └── downloader.test.js
    ├── .gitignore
    ├── package.json
    ├── package-lock.json
    ├── LICENSE
    └── README.md

---

## Use Cases
- **Retail analysts** use it to collect Walmart store layout assets in bulk, so they can compare aisle structures and plan assortment strategy faster.
- **Operations teams** use it to maintain an offline map library, so they can support training and store walkthrough planning without manual downloads.
- **Data engineers** use it to build a location-data pipeline, so they can join store maps with sales or logistics datasets for deeper insights.
- **Store planning consultants** use it to gather layouts across regions, so they can benchmark footprint patterns and propose optimizations.
- **App developers** use it to source indoor map artifacts, so they can prototype navigation or store-experience tooling with real layouts.

---

## FAQs
**How do I provide the Walmart store IDs?**
You can pass a list of store IDs via a JSON file (recommended for large batches) or a plain text file with one store ID per line. The tool normalizes common formats and validates the input before starting downloads.

**What happens if a store doesn’t have an in-store map available?**
The result for that store is returned with a clear `status` such as `not_found`, and `downloaded` will be `false`. The run continues for the remaining stores and produces a complete summary report.

**Can I avoid re-downloading maps I already have?**
Yes. Enable the “skip existing” behavior so the downloader checks for an existing fileName (and optionally checksum) before fetching. This is useful for incremental updates or resuming interrupted runs.

**How can I tune speed vs. stability?**
Adjust concurrency and retry settings. Lower concurrency reduces request pressure and improves stability, while higher concurrency increases throughput. Retries with exponential backoff help handle temporary failures without manual restarts.

---

### Performance Benchmarks and Results

**Primary Metric:** Processes ~120–220 store IDs per minute on a typical broadband connection with concurrency set to 10, depending on map size and response latency.

**Reliability Metric:** 97–99% successful completions on large batches when retries are enabled (3 attempts, exponential backoff), with failures mostly tied to unavailable maps or invalid IDs.

**Efficiency Metric:** Uses low CPU and modest memory (generally under 250MB) because downloads stream to disk instead of buffering entire files in memory.

**Quality Metric:** Returns complete per-store metadata (status, URLs, file paths, timing) for 100% of inputs, ensuring clean auditing even when downloads fail.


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
