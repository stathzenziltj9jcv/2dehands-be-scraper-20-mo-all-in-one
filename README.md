# 2dehands.be Scraper
> A production-ready scraper for extracting rich listings data from Belgium’s largest online marketplaces. It helps analysts and businesses collect structured marketplace data for pricing, research, and inventory insights with speed and reliability.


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
  If you are looking for <strong>2dehands-be-scraper-20-mo-all-in-one</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts detailed public listings data from Belgium-based classified marketplaces, consolidating results into a clean and flexible dataset.
It solves the challenge of collecting consistent, structured data across multiple categories and regions.
It is built for analysts, resellers, researchers, and teams that rely on accurate marketplace intelligence.

### Marketplace Intelligence for Belgium
- Supports both Dutch and French marketplace domains from one workflow
- Handles pagination automatically for complete result coverage
- Adapts to any category using a flexible data model
- Designed for stability on large result sets

## Features
| Feature | Description |
|----------|-------------|
| Dual-domain support | Collects data from multiple regional marketplace domains seamlessly. |
| Keyword & URL search | Scrape by search terms or direct category and listing URLs. |
| Automatic pagination | Traverses all result pages until limits are reached. |
| Flexible attributes model | Captures category-specific details without schema breaks. |
| Structured exports | Produces analysis-ready data for downstream workflows. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| url | Full public URL of the listing. |
| itemId | Unique identifier assigned to the listing. |
| title | Listing headline or title text. |
| description | Full item description provided by the seller. |
| price | Numerical price value. |
| priceType | Fixed or bidding-based pricing type. |
| location | City or region associated with the listing. |
| date | Date the item was posted. |
| imageUrl | Primary image URL of the listing. |
| sellerName | Display name of the seller. |
| sellerId | Unique seller identifier. |
| sourceSite | Marketplace domain where the listing appears. |
| features | Category-specific attributes in a flexible object. |

---
## Example Output

    [
          {
            "url": "https://www.2dehands.be/v/computers-en-software/windows-laptops/m2301344952-laptop-nodig-voor-school",
            "itemId": "m2301344952",
            "title": "Laptop nodig voor school?",
            "description": "Laptop nodig voor school? Koensecondhandlaptops.be of kom vrijblijvend kijken in lint na afspraak.",
            "price": 260,
            "priceType": "FIXED",
            "location": "Lint",
            "date": "Vandaag",
            "imageUrl": "https://images.2dehands.com/api/v1/listing-twh-p/images/8e/8e814277-a0fa-45d9-b600-7d15c4581194.jpg",
            "sellerName": "D.K.",
            "sellerId": 27798286,
            "sourceSite": "2dehands.be",
            "features": {
                  "totalmemory": "256 GB",
                  "screenSize": "15 inch",
                  "delivery": "Ophalen of Verzenden",
                  "condition": "Zo goed als nieuw"
            }
          }
        ]

---
## Directory Structure Tree

    2dehands-2ememain-be-scraper/
    ├── src/
    │   ├── index.js
    │   ├── crawler/
    │   │   ├── browserController.js
    │   │   └── pagination.js
    │   ├── extractors/
    │   │   ├── listingParser.js
    │   │   └── featuresMapper.js
    │   ├── utils/
    │   │   ├── helpers.js
    │   │   └── validators.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── input.sample.json
    │   └── output.sample.json
    ├── package.json
    └── README.md

---
## Use Cases
- **Market analysts** use it to compare pricing trends, so they can understand regional demand.
- **Resellers** use it to monitor second-hand values, so they can price inventory competitively.
- **Researchers** use it to study marketplace behavior, so they can identify emerging trends.
- **E-commerce teams** use it to track competitor listings, so they can react faster to market changes.

---
## FAQs
**Does this work across all product categories?**
Yes. The scraper uses a flexible features object that adapts automatically to each category.

**Can I limit how many listings are collected?**
You can specify a maximum item count to control run size and resource usage.

**Is the data structured consistently?**
All universal fields are always present, while category-specific data is grouped cleanly.

**Can the output be used in analytics tools?**
Yes. The data structure is designed for easy ingestion into spreadsheets, databases, and dashboards.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes hundreds of listings per minute on average across common categories.

**Reliability Metric:** Maintains a high completion rate on multi-page searches with stable session handling.

**Efficiency Metric:** Optimized pagination minimizes redundant page loads and resource usage.

**Quality Metric:** Delivers high field completeness with consistent extraction across regions and categories.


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
