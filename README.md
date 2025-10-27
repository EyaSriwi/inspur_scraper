# Inspur Web Scraping Project – Data Pipeline Output

## 📌 Project Objective
This project captures and organizes product and documentation data from the Inspur website. The pipeline is designed to:

1. Scrape hierarchical topics and sub-topics with full breadcrumbs.
2. Extract product metadata, documentation, images, software, and trainings.
3. Normalize data into structured JSON (`products.json`) and metadata files (`metadata.json`) for downstream processing.

---

## Output Folder Structure


**Notes:**
- Each folder containing files includes a `metadata.json` to track source, version, and additional attributes.
- Folder names are standardized for downstream ETL ingestion.

---

## Key Artifacts

### 1. `products.json`
A comprehensive record of all scraped products, including:

- `Product`: Name of the product.
- `Status`, `Pricing`, `Topology`: Product specifications (when available).
- `description` / `summary`: Short textual description.
- `pdf_link` / `pdf_filename`: Downloaded documentation (null if unavailable).
- `product_page_link`: Original URL for reference.
- `image_url`: Main product image.
- `breadcrumbs`: Full hierarchical path for topic navigation.

This JSON is ready for integration into dashboards, databases, or further ETL pipelines.

---

### 2. `metadata.json`
Provides detailed tracking for each folder’s files:

- `name`: Filename
- `file_path`: Relative path in project
- `version`, `date`, `language`, `description`: Optional metadata
- `url`: Original source URL

**Purpose:** Enables reproducibility and validation of scraped data.

---

## Data Pipeline Considerations
- **Hierarchy Integrity:** All topics maintain parent-child relationships with full breadcrumbs.
- **File Validation:** Only successfully downloaded files are included; 404 errors or unavailable PDFs are logged in metadata.
- **Markdown Conversion:** HTML pages are converted to Markdown for readability and downstream processing.
- **Deduplication:** All resources are deduplicated to ensure storage efficiency.

