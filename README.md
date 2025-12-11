# Bershka Scraper
> A fast and reliable solution for collecting structured product data from Bershka websites across all countries and languages. Designed for scalable extraction, this scraper captures detailed product attributes, images, pricing, and availability. Ideal for teams needing accurate e-commerce insights at scale.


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
  If you are looking for <strong>bershka</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This scraper automates the extraction of product information from Bershka. It helps users gather structured data for product research, pricing analysis, stock tracking, and competitive insights.
It is suitable for data analysts, automation workflows, retail intelligence tools, and e-commerce teams.

### Product-Focused Data Extraction
- Scrapes full website, category pages, or individual product pages.
- Handles all Bershka country sites and language variations.
- Automatically deduplicates results across multiple URLs.
- Efficiently extracts detailed color, size, and variant information.
- Optimized for accuracy even when product variations appear as separate results.

## Features
| Feature | Description |
|--------|-------------|
| Multi-URL Support | Scrape entire websites, categories, or product pages in one run. |
| Deep Product Extraction | Captures full details: colors, sizes, composition, care info, sustainability, media, etc. |
| Deduplication | Removes repeated product entries across multiple start URLs. |
| Granular Limits | Configure max subcategories and max results per run. |
| Optimized Performance | Efficient bandwidth usage reduces run time and resource cost. |
| Handles Dummy Products | Filters out blank/dummy results to ensure clean datasets. |
| Reliable Output | JSON structure preserves complex product variant details. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| id | Unique product identifier. |
| name | Product title as shown on the page. |
| description | Short description of the product. |
| longDescription | Extended product description. |
| price | Current product price. |
| oldPrice | Previous price if discounted. |
| colors | Summary of available color names. |
| sizes | Summary of available sizes. |
| mainImage | Primary display image URL. |
| category | Product category path. |
| categoryPage | Original category URL scraped from. |
| productPage | Direct link to the product page. |
| colorsSizesImagesJSON | Full variant structure containing colors, sizes, SKUs, and images. |
| composition | Material composition data. |
| compositionDetail | Detailed composition with parts and percentages. |
| care | Product care instructions. |
| sustainability | Sustainability attributes and indicators. |
| certifiedMaterials | Certification-related details. |
| availabilityDate | First available date timestamp. |
| traceability | Manufacturing and supply chain information. |
| website | Country-specific Bershka domain from which the product was scraped. |

---
## Example Output


    {
        "id": 176011023,
        "name": "Mega baggy jeans",
        "description": "",
        "longDescription": "",
        "reference": "00351352-V2025",
        "displayReference": "0351/352",
        "productType": "Clothing",
        "mainImage": "https://static.bershka.com/assets/public/f1fa/df1f/8cc84ba7a5f7/59920947066e/00351352800-a4o/00351352800-a4o.jpg?ts=1737039457826",
        "colors": "Black, Green",
        "sizes": "26, 28, 29, 30, 31, 32, 34, 36",
        "price": 4999,
        "oldPrice": null,
        "keyword": "mega-baggy-jeans",
        "category": "men/clothes/jeans-n3676",
        "availabilityDate": "2024-11-14 08:28:24.0",
        "colorsSizesImagesJSON": [
            {
                "id": "800",
                "name": "Black",
                "xmedia": [...],
                "sizes": [...]
            },
            {
                "id": "525",
                "name": "Green",
                "xmedia": [...],
                "sizes": [...]
            }
        ],
        "isBuyable": true,
        "composition": [...],
        "care": [...],
        "website": "https://www.bershka.com/gb/",
        "productPage": "https://www.bershka.com/gb/mega-baggy-jeans-c0p176011023.html"
    }

---
## Directory Structure Tree


    Bershka (IMPORTANT :!! always keep this name as the name of the apify actor !!! Bershka )/
    ├── src/
    │   ├── runner.js
    │   ├── extractors/
    │   │   ├── product_parser.js
    │   │   ├── category_parser.js
    │   │   └── utils_normalize.js
    │   ├── outputs/
    │   │   └── json_exporter.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── package.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Market researchers** gather product data to analyze trends, pricing strategies, and seasonal shifts.
- **E-commerce teams** monitor competitors’ catalogs to optimize pricing and stock decisions.
- **Data analysts** integrate Bershka product data into dashboards for reporting and forecasting.
- **Developers** build tools that require automated ingestion of detailed product attributes.
- **Fashion aggregators** maintain up-to-date product listings across multiple regions.

---
## FAQs
**Q1: Why are fewer products returned than the max_results I set?**
Some product variations appear as separate items on-site but represent one unified product. The scraper groups them, reducing total unique results.

**Q2: What should I do if the scraper logs show 403 errors?**
This indicates temporary blocking. Re-running usually resolves it, as blocks can occur during high traffic or protective measures.

**Q3: Does the scraper support multiple Bershka country websites?**
Yes, it supports all countries and languages and automatically adjusts to each domain’s structure.

**Q4: Why do some products have missing fields?**
Occasionally, the site serves placeholder products with incomplete details. These are filtered out to keep datasets clean.

---
### Performance Benchmarks and Results

**Primary Metric:**
Processes roughly 1,000 products in about 5 minutes under typical conditions.

**Reliability Metric:**
Maintains a high success rate, with automatic handling of dummy entries and variant grouping.

**Efficiency Metric:**
Optimized data flow minimizes bandwidth consumption, reducing operational costs during long runs.

**Quality Metric:**
Returns structured and complete product data with accurate variant mapping across sizes, colors, and image sets.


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
