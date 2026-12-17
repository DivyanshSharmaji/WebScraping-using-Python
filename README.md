### Project Name: Scraping Job Postings
This project uses Python libraries(BS4, requests &amp; Pandas) to scrape job postings from a job website(www.shine.com).

### Objective: 
○ Write a Python script to scrape job postings from a job website (e.g., Shine.com) for a specific keyword.

### Instructions:
 ○	Use requests to access the job listing page with the specified keyword (e.g., "Python Developer").
 ○	Use BeautifulSoup to parse the page and extract job titles, company names, locations, and brief descriptions.
 ○	Display the extracted information in a structured format (e.g., table).
 ○	Save the scraped job postings to a CSV file.

### Pre-requisites:
1. Install python in your computer 
2. Run the following commands in the shell: 
  a. Pip install pandas 
  b. Pip install bs4 
  c. Pip install requests 
  d. Pip install html5lib 
3. Run the script in shell as: Python Project.py 
4. Enter the desired inputs 
5. The job postings will be saved to a CSV file named shine_job.csv



# 🕸️ Job Listing Web Scraper with Python

## 📖 Overview
This project uses Python to collect job-listing information from Shine.com and save the collected records to a CSV file named `shine_job.csv`. The script uses Requests to fetch web pages, BeautifulSoup to read HTML, and pandas to organise the output.

Web pages can change at any time. The scraper depends on page elements and CSS classes used by the site when the code was written, so it may need updates to work with the current website.

## 💡 Motivation
Searching for many job listings one by one can take time. This project demonstrates how web scraping can collect selected listing details and store them in a format that can be opened in a spreadsheet.

## ✨ Features
- Uses a search keyword as an input to the scraping workflow.
- Sends HTTP requests to Shine.com pages.
- Parses job-card HTML with BeautifulSoup.
- Extracts job details using page element selectors.
- Uses pandas to organise the collected records.
- Saves the output to `shine_job.csv`.
- Includes a project report PDF in the repository.

## 🧰 Tech Stack
- **Language:** Python 3
- **HTTP requests:** `requests`
- **HTML parsing:** BeautifulSoup (`bs4`)
- **Data handling:** pandas
- **HTML parser:** `html5lib`
- **Output:** CSV

## 🏗 Architecture
```mermaid
flowchart TD
    A[User search keyword] --> B[Python scraper]
    B --> C[HTTP request to job-search page]
    C --> D[HTML response]
    D --> E[BeautifulSoup parsing]
    E --> F[Extract job-card fields]
    F --> G[pandas table]
    G --> H[shine_job.csv]
```

## 🔬 Methodology
1. Get the job-search keyword used by the script.
2. Build or request the relevant Shine.com search page.
3. Download the HTML using Requests.
4. Parse the HTML with BeautifulSoup.
5. Find job cards using the CSS classes in the script.
6. Extract available job details and organise them in a pandas DataFrame.
7. Save the collected data as `shine_job.csv`.

Only scrape websites where you have permission and where the site's terms, robots instructions, and applicable laws allow it. Do not overload a website with requests or collect personal information unnecessarily.

## 📦 Installation
Install Python 3 and the required packages:

```bash
python -m pip install pandas requests beautifulsoup4 html5lib
```

## ▶️ Execution
From the project folder, run:

```bash
python Project.py
```

Follow the script's prompt for the job-search keyword. When the run completes, check `shine_job.csv` for the collected records. If the site has changed its HTML layout, the selectors in `Project.py` may need to be updated.

## 📊 Results
The expected output is a CSV file containing the job details collected by the script. The repository also includes `shine_job.csv` as an example output. No scraping accuracy or coverage benchmark is reported.

## 🔮 Future Improvements
- Add request timeouts, retry handling, and clear error messages.
- Check robots instructions and site terms before each scraping run.
- Add rate limiting so the website is not overloaded.
- Make the target URL and CSS selectors easy to configure.
- Validate missing fields and remove duplicate job records.
- Add tests using saved sample HTML pages.
- Record the date and search keyword for each exported dataset.
