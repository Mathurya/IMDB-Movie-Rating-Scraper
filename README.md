PROJECT OVERVIEW
Objective:
To develop an automated tool that extracts movie rankings, titles, release years, and IMDb ratings from the Top 250 Movies list, then exports the data in a structured CSV format for analysis and personal use.

Scope:
•	Single-platform focus (IMDb Top 250 Movies)
•	Real-time movie data extraction
•	Dynamic content handling with JavaScript rendering
•	CSV export functionality
•	Command-line execution via CMD
•	Optional headless browser mode

Key Features:
•	Dynamic Movie Scraping: Uses Selenium to load and extract JavaScript-rendered content
•	Top Movie Rankings: Scrapes movie name, year, rating, and ranking position
•	Structured Output: Saves extracted data to CSV for easy access and analysis
•	Headless Mode (Optional): Can run without opening a browser window
•	Expandable Architecture: Easily extendable to scrape individual movie pages for cast, genre, director details

Technology Stack:
•	Python 3.x - Core programming language
•	Selenium WebDriver - Browser automation and dynamic content handling
•	ChromeDriver - Chrome browser driver for Selenium
•	Pandas - Data manipulation and CSV export
•	Time - Delay control for page loading
•	WebDriver Manager - Auto-downloading ChromeDriver for compatibility
•	CSV - Output format for structured data storage

Project Structure
- "imdb_scraper.py" – Main Python scraping program.
- "imdb_top_250.csv" – CSV file containing movie details.
- "README.md" – Project documentation.
- "requirements.txt" – Required Python libraries.

Installation

Install the required libraries:

pip install -r requirements.txt

How to Run
1. Install Python.
2. Install the required libraries.
3. Make sure Google Chrome is installed.
4. Run the Python program:
python imdb_scraper.py
5. The extracted movie information will be saved in a CSV file.

Output
The project generates a CSV dataset containing:
- Movie Title
- Release Year
- IMDb Rating

Author
Mathurya R.

