# AckoDrive Web Scraper & Data Analysis

This project is a web scraping and data analysis tool designed to extract car listing details from **AckoDrive.com**. The specific focus of this implementation is on **Maruti Suzuki** vehicles located in **Mumbai**.

The project was developed as a "Minor Project" by **Team A** at **Evoastra Ventures (OPC) Pvt. Ltd** to demonstrate skills in handling dynamic web content, data cleaning, and dataset structuring.

## 📌 Project Overview

The primary objective was to scrape real-time car inventory data, clean the unstructured HTML output, and format it into a usable CSV for analysis.

**Key Features:**
* **Dynamic Scraping:** Uses Selenium to handle infinite scrolling and JavaScript-rendered content.
* **Data Cleaning:** Normalizes inconsistent text formats (e.g., fuel types, price ranges) using Python string manipulation.
* **Automated Export:** Saves the final dataset automatically to `ackodrive_cars.csv`.

## 🛠️ Tech Stack

* **Language:** Python 3.x
* **Web Scraping:** Selenium WebDriver
* **Driver Management:** Webdriver Manager (Chrome)
* **Data Manipulation:** Pandas

## ⚙️ Installation & Setup

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    ```

2.  **Install the required dependencies:**
    The notebook uses the following libraries. You can install them via pip:
    ```bash
    pip install webdriver-manager selenium pandas
    ```
   

3.  **Run the Scraper:**
    Open the Jupyter Notebook `ackodrive_scraper.ipynb` and execute the cells sequentially to install drivers, setup the browser, and scrape the data.

## 🚀 Methodology

1.  **Initialization:** The script sets up a Headless Chrome browser (no GUI) to run in the background.
2.  **Navigation:** It navigates to the Maruti Suzuki collection page on AckoDrive.
3.  **Dynamic Loading:** The script executes JavaScript to scroll to the bottom of the page repeatedly until all cars are loaded (handling "lazy loading").
4.  **Extraction:** It parses specific CSS Selectors (`BuyCarCard`) to extract:
    * Model Name
    * Fuel Type & Transmission
    * Price Range
    * Variant Count
5.  **Transformation:** Data is structured into a Pandas DataFrame, and static fields (Year: 2025, Location: Mumbai) are applied based on the filter context.

## 📊 Data Insights

Based on the 27 unique models scraped for this project, the following insights were derived:

* **New Inventory Only:** All listings scraped were **2025 models** with **0 KM driven**, indicating AckoDrive lists only new or upcoming vehicles.
* **Fuel Diversity:** There is a strong presence of **CNG** and **Hybrid** options alongside standard Petrol, reflecting a push for fuel efficiency.
* **Transmission Availability:** Almost all models offer both Manual and Automatic transmissions.
* **Price Segmentation:**
    * *Entry Level:* ₹5.5L - ₹9.9L (e.g., Wagon R, Swift)
    * *Mid-Range:* ₹6.6L - ₹15L (e.g., Baleno, Brezza)
    * *Premium:* ₹12.4L - ₹22L (e.g., Grand Vitara)

## 📄 Dataset Structure

The final output `ackodrive_cars.csv` contains the following columns:
* `Model`
* `Brand`
* `Fuel Type`
* `Transmission`
* `Price`
* `Variant`
* `Kilometers Driven` (Default: 0)
* `Number of Owners` (Default: 1)
* `Year of Manufacture` (Default: 2025)
* `Location` (Default: Mumbai)

---
*Presented by Team A - Evoastra Ventures (OPC) Pvt. Ltd*
