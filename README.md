# Book Price & Rating Finder 

A beginner-friendly Python web scraping project that extracts book information from Books to Scrape, processes the collected data using Pandas, and finds books based on user-selected rating and price.

## Project Overview

This project collects book information from multiple pages of the Books to Scrape website.

The extracted data is stored in a CSV file and processed using Pandas. Users can enter their preferred rating and minimum price to find matching books.

## Features

- Extract book titles.
- Extract book prices.
- Extract book ratings.
- Extract book URLs.
- Scrape multiple pages automatically.
- Save extracted information into a CSV file.
- Convert ratings into numerical values.
- Convert prices into float values.
- Filter books using rating and price.
- Display the top 10 matching books.

## Technologies Used

- Python
- Requests
- BeautifulSoup
- Pandas
- Google Colab

## Data Source

https://books.toscrape.com/

## How It Works

1. Send HTTP requests to the website.
2. Parse HTML using BeautifulSoup.
3. Extract book information from each page.
4. Navigate through pagination to collect more data.
5. Save the extracted data into `books_data.csv`.
6. Load the CSV file using Pandas.
7. Clean and transform the data.
8. Accept rating and price from the user.
9. Filter matching books and display the top 10 results.

## Dataset Columns

| Column | Description |
|---|---|
| Title | Book title |
| Price | Book price in GBP |
| Rating | Book rating (1–5) |
| Book_URL | Individual book page |

## Installation

Install the required libraries:

```bash
pip install requests beautifulsoup4 pandas
```

## How to Run

1. Open the project notebook in Google Colab.
2. Run the installation and scraping cells.
3. Extract and save the dataset.
4. Enter your desired rating.
5. Enter your minimum book price.
6. View the matching books.

## Example

Input:

- Rating: 5
- Minimum Price: 40

Output:

Displays up to 10 books with a rating of 5 and a price greater than or equal to £40.

## What I Learned

- Understanding HTML structure.
- Extracting information using BeautifulSoup.
- Working with multiple web pages.
- Handling CSV files.
- Data cleaning and preprocessing using Pandas.
- Type conversion and conditional filtering.

## Future Improvements

- Add sorting by price.
- Add a graphical user interface.
- Visualize book prices and ratings.
- Store scraped information in a SQL database.
