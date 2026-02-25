# Python Scraper Collection

**A repository of automated web scrapers and data analysis notebooks.**

This project contains a collection of Python scripts and Jupyter Notebooks designed to extract, process, and analyze data from various web sources. It covers everything from simple HTML parsing to handling dynamic, JavaScript-heavy websites.
---

## 🛠️ Prerequisites & Installation

### 1. Clone the repository

```bash
git clone https://github.com/ustaezav/scraper.git
cd scraper

```

### 2. Set up a Virtual Environment (Recommended)

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

```

### 3. Install Dependencies

```bash
pip install -r requirements.txt

```

*Note: If you are using **Playwright**, you may also need to install the browser binaries:*

```bash
playwright install

```

---

## 🚀 Usage

### Running Scripts

To run a standalone scraper, navigate to the `scripts/` directory and execute:

```bash
python scripts/example_1.py

```

### Using Notebooks

For interactive data exploration:

1. Launch Jupyter: `jupyter notebook`
2. Open `notebooks/exploration.ipynb` to see how the data is parsed step-by-step.

---

## Included Scrapers

| Target Site | Tool Used | Output Format | Description |
| --- | --- | --- | --- |
| **Example.com** | BeautifulSoup | `.csv` | Extracts product titles and prices. |
| **Dynamic-JS-Site** | Selenium | `.json` | Handles infinite scroll to fetch user reviews. |
| **Public-API** | Requests | `.sql` | Fetches structured data from a REST endpoint. |

---

## Ethical & Legal Disclaimer

**Important:** This project is for educational purposes only. When scraping, please:

* **Check the `robots.txt**` file of the target website (e.g., `https://example.com/robots.txt`).
* **Respect Rate Limits:** Do not bombard servers with requests. Use `time.sleep()` between calls.
* **Review Terms of Service:** Ensure your scraping activities comply with the website's legal policies.
* **Privacy:** Avoid scraping personally identifiable information (PII).

---

## Contributing

Feel free to open an issue or submit a pull request if you have a new scraper or a fix for an existing one.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingScraper`)
3. Commit your Changes (`git commit -m 'Add some AmazingScraper'`)
4. Push to the Branch (`git push origin feature/AmazingScraper`)
5. Open a Pull Request

---

##  License

Distributed under the MIT License. See `LICENSE` for more information.

---

**Would you like me to generate a specific `requirements.txt` file or a boilerplate `basic_scraper.py` script to go along with this?**