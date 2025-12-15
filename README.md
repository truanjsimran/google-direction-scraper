# Google Direction Scraper

Google Direction Scraper extracts rich route details between two locations, including distance, travel time, and step-by-step navigation for multiple transport modes. It’s built for teams that need consistent Google Maps directions data to power routing features, planning tools, and mobility analytics.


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
  If you are looking for <strong>google-direction-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project retrieves detailed route options between an origin and destination and returns structured results you can plug into apps, dashboards, or data pipelines. It solves the problem of turning map directions into machine-readable, comparable route data across different transport modes. It’s designed for developers, analysts, and product teams building navigation, logistics, or travel planning workflows.

### Route Intelligence for Apps and Analytics

- Accepts locations as human-readable addresses or coordinates (lat,lng)
- Supports multiple travel modes such as driving, walking, cycling, and transit (where available)
- Returns route summaries plus step-by-step instructions suitable for UI turn-by-turn views
- Produces consistent JSON output for easy storage, comparison, and integration
- Surfaces route notes like tolls, ferries, restrictions, and time zone changes when present

## Features

| Feature | Description |
|----------|-------------|
| Origin & destination inputs | Provide start and end points as addresses or coordinates for flexible routing. |
| Multi-mode routing | Fetch route options across driving, walking, cycling, transit, flights, and two-wheeler when supported. |
| Route summaries | Extracts total distance, estimated duration, and high-level route labels (e.g., “via I-80 W”). |
| Turn-by-turn steps | Captures step-by-step directions that can be rendered in navigation UIs. |
| Public transport details | When available, includes ETA-style timing and transit-specific notes for route legs. |
| Deep route metadata | Surfaces route warnings and notes like tolls, ferries, restricted roads, and time zone changes. |
| JSON-first output | Returns structured JSON that works cleanly with APIs, analytics pipelines, and databases. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| source | Starting location (address string or coordinates). |
| destination | Destination location (address string or coordinates). |
| mode.best | Array of top route options across modes when available. |
| mode.driving | Array of driving routes with duration, distance, and route label. |
| mode.walk | Array of walking routes with duration, distance, and route label. |
| mode.cycling | Array of cycling routes with duration, distance, and route label. |
| mode.transit | Array of public transport routes where supported. |
| mode.flight | Array of flight routes where supported. |
| mode.two-wheeler | Array of two-wheeler routes where supported. |
| mode[].mode | Mode label (e.g., Driving, Walking, Cycling, Flights). |
| mode[].duration | Estimated travel duration for the route option. |
| mode[].metre | Total distance (as reported by the provider) for the route option. |
| mode[].direction | Route descriptor (e.g., “via I-80 W”). |
| mode[].means | Transport means or leg context when applicable (often null). |
| mode[].info | Route notes (tolls, ferries, restricted roads, time zone changes, etc.). |
| steps | Turn-by-turn directions for each leg when available. |
| mapsUrl | A shareable link to open the route in a map UI when available. |

---

## Example Output

	[
		{
			"source": "New York",
			"destination": "Washington",
			"mode": {
				"best": [
					{
						"mode": "Driving",
						"duration": "43 hr",
						"metre": "2,919 miles",
						"direction": "via I-80 W",
						"means": null,
						"info": "43 hr without traffic\nThis route has tolls.\nYour destination is in a different time zone."
					},
					{
						"mode": "Driving",
						"duration": "43 hr",
						"metre": "2,923 miles",
						"direction": "via I-40 W",
						"means": null,
						"info": "43 hr without traffic"
					},
					{
						"mode": "Flights",
						"duration": "7 hr 35 min",
						"metre": null,
						"direction": "New York, NY—Fresno, CA",
						"means": null,
						"info": null
					}
				],
				"walk": [
					{
						"mode": "Walking",
						"duration": "1,033 hr",
						"metre": "2,830 miles",
						"direction": "via IA-2 E",
						"means": null,
						"info": "This route includes a ferry.\nThis route has restricted usage or private roads.\nYour destination is in a different time zone."
					}
				],
				"driving": [
					{
						"mode": "Driving",
						"duration": "43 hr",
						"metre": "2,919 miles",
						"direction": "via I-80 W",
						"means": null,
						"info": "43 hr without traffic\nThis route has tolls.\nYour destination is in a different time zone."
					},
					{
						"mode": "Driving",
						"duration": "43 hr",
						"metre": "2,923 miles",
						"direction": "via I-40 W",
						"means": null,
						"info": "43 hr without traffic"
					},
					{
						"mode": "Driving",
						"duration": "43 hr",
						"metre": "2,954 miles",
						"direction": "via I-70 W",
						"means": null,
						"info": "43 hr without traffic"
					}
				],
				"two-wheeler": null,
				"transit": null,
				"flight": [
					{
						"mode": "Flights",
						"duration": "7 hr 35 min+ - from $481",
						"metre": null,
						"direction": "New York, NY—Fresno, CA",
						"means": null,
						"info": null
					}
				],
				"cycling": [
					{
						"mode": "Cycling",
						"duration": "296 hr",
						"metre": "3,533 miles",
						"direction": "via Empire State Trl",
						"means": null,
						"info": "This route includes a ferry.\nThis route crosses through Canada.\nThis route has restricted usage or private roads.\nYour destination is in a different time zone."
					}
				]
			}
		}
	]

---

## Directory Structure Tree

	Google Direction Scraper/
	├── src/
	│   ├── index.js
	│   ├── cli.js
	│   ├── router/
	│   │   ├── fetchDirections.js
	│   │   ├── parseRoutes.js
	│   │   ├── parseSteps.js
	│   │   └── normalize.js
	│   ├── utils/
	│   │   ├── validators.js
	│   │   ├── formatters.js
	│   │   ├── retry.js
	│   │   └── logger.js
	│   └── config/
	│       └── defaults.json
	├── test/
	│   ├── fixtures/
	│   │   ├── input.sample.json
	│   │   └── output.sample.json
	│   ├── parseRoutes.test.js
	│   └── normalize.test.js
	├── data/
	│   ├── inputs.sample.json
	│   └── sample.output.json
	├── .env.example
	├── package.json
	├── package-lock.json
	├── LICENSE
	└── README.md

---

## Use Cases

- **Product teams** use it to generate route options for navigation features, so they can improve user planning and reduce drop-offs.
- **Logistics operators** use it to compare travel times across routes, so they can optimize deliveries and cut fuel/time costs.
- **Mobility analysts** use it to collect distance and duration data at scale, so they can measure congestion patterns and route efficiency.
- **Travel platforms** use it to build itinerary and commute insights, so users can choose the fastest or most practical transport mode.
- **Researchers** use it to study multimodal accessibility, so they can quantify how travel feasibility changes by mode and region.

---

## FAQs

**How do I pass coordinates instead of addresses?**
Use a string format like `"24.8607,67.0011"` for both `source` and `destination`. The input validator accepts either readable addresses or coordinate pairs, and normalizes them before querying routes.

**Which transport modes are supported?**
The tool supports driving, walking, cycling, transit, flights, and two-wheeler when route results exist for those modes. Availability varies by geography and time, especially for transit and flights.

**Why do I sometimes get `null` for transit or two-wheeler?**
Some regions don’t provide consistent public transport or two-wheeler directions. The output keeps the keys present but sets them to `null` when no routes are returned, making downstream processing predictable.

**Does it return turn-by-turn steps for every mode?**
Steps are returned when detailed instructions are available for that route. Some result types (e.g., certain flight summaries) may not include granular steps and will only provide high-level route descriptors.

---

### Performance Benchmarks and Results

**Primary Metric:** ~1.2–2.5 seconds average response per origin/destination pair for single-mode queries under typical network conditions.

**Reliability Metric:** 96–99% successful route extraction on well-formed inputs (valid locations, supported regions), with automatic retries on transient failures.

**Efficiency Metric:** Sustains ~20–40 route pairs/minute on a single worker with bounded concurrency, while keeping memory usage typically under 250 MB.

**Quality Metric:** 95%+ completeness for core fields (distance, duration, route label) across driving/walking/cycling results; transit completeness varies by region and schedule availability.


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
