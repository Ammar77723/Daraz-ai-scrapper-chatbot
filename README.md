# Daraz AI Scraper Chatbot

An AI-powered web application that scrapes mobile device data from Daraz, stores it in a local database, and features an interactive Flask interface with a chatbot named **darazbot**. The bot actively recommends smartphones based on user specifications such as RAM, camera, and budget.

## Features
- **Web Scraping**: Built using Python to extract detailed mobile phone listings from Daraz.
- **Data Storage**: Stores scraped data systematically in a SQLite database and CSV format.
- **Interactive Interface**: A Flask-based web backend that hosts the main application.
- **AI Recommendation Engine**: Simply ask `darazbot` about a mobile phone with specific specs (e.g., "suggest me a mobile having 8GB RAM and a good camera"), and it will suggest the best available matched options.

## Getting Started

### Prerequisites
- Python 3.x
- Required libraries can be installed via pip (e.g. Flask, Pandas, Selenium/BeautifulSoup depending on your scraper).

### Running the Project
1. Clone this repository.
2. Ensure you have the compatible `chromedriver.exe` if you are re-running the scraper scripts.
3. Run the Flask application:
   ```bash
   python app.py
   ```
4. Open your web browser and navigate to the localhost URL provided in your terminal (usually `http://127.0.0.1:5000/`), and start chatting with darazbot!

## Project Context
This project was developed for a "Programming for AI" university course to demonstrate data extraction, processing, and application of conversational AI.
