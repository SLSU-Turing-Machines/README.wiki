# Dataset Collection and Preprocessing

To build our dataset for phishing detection, we used a combination of publicly available phishing datasets and additional data collected from URLs. Our goal was to curate a clean, diverse, and usable dataset for training and evaluation.

### Data Sources

We sourced data from multiple platforms providing phishing and legitimate website information. These include datasets in CSV format containing pre-classified URLs and raw URL lists requiring further processing.

### Preprocessing and Cleaning

The datasets we obtained were not immediately usable, so we performed the following preprocessing steps:

1. **Duplicate Removal**  
   We filtered out duplicate entries to ensure each sample in our dataset was unique.

2. **URL Validation and Filtering**  
   Many raw datasets contained inactive, malformed, or inaccessible URLs. To address this, we used a custom script (`check_url_validity.py`) to validate each URL. This script:
   - Checks the status of each URL using HTTP requests.
   - Filters out dead or invalid links.
   - Outputs a cleaned list of accessible URLs.

3. **Web Content Extraction**  
   For datasets consisting solely of URLs without metadata or web content, we developed a second script (`url_scraper.py`). This script:
   - Visits each valid URL.
   - Extracts HTML content and relevant metadata (e.g., page title, text content).
   - Saves the content in a structured format for later analysis and feature extraction.

   We created two versions of this script:
   - One for **batch scraping downloaded datasets**.
   - One for **live scraping based on filtered URLs**.

4. **Labeling**  
   Entries from known phishing sources were labeled accordingly. For datasets lacking labels, we cross-referenced the URLs with verified phishing domain lists and manually labeled where necessary.

### Final Dataset Structure

After processing, our dataset contains:
- URL
- Label (Phishing or Legitimate)
- HTML Content (if available)
- Metadata (optional)

The cleaned and structured dataset is now ready for feature engineering and model training.
