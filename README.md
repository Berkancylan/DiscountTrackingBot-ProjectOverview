# Discount Tracking Bot (Console Application)

A high-performance **.NET 8** console application designed to monitor price changes on specific e-commerce websites and send instant notifications via **Telegram**.

> [!IMPORTANT]
> This repository is a **technical showcase** for architectural and documentation purposes. The source code is hosted in a **private repository** to protect security configurations and private API keys.

---

### Tech Stack & Libraries

The project is built with a focus on modern .NET standards and efficient data processing:

* **Runtime:** `.NET 8.0` (Latest LTS version for optimal performance).
* **Web Scraping:** `HtmlAgilityPack` – Used for robust HTML parsing and data extraction.
* **Database:** `Microsoft.Data.SqlClient` – Handles SQL Server connections for tracking price history.
* **Messaging:** `Telegram.Bot` – Full integration with Telegram API for real-time user alerts.
* **Concurrency:** `System.Threading` – Implemented for non-blocking asynchronous task management.

---

### Core Features

* **Real-Time Monitoring:** Periodically crawls target product pages to detect updates.
* **Smart Alerts:** Automatically detects price drops and sends a formatted notification including:
    * Product Name
    * Old Price vs. New Price
    * Discount Percentage
    * Direct Purchase Link
* **Data Persistence:** Records all price movements in a SQL database for future trend analysis.
* **Async-First Design:** Optimized for low resource consumption using `async/await` patterns.

---

### Project Architecture

The application follows a clean, modular structure:

1.  **Scraper Engine:** Extracting and sanitizing data from target web sources.
2.  **Logic Controller:** The "brain" that compares new data with database records to decide if an alert is needed.
3.  **Messenger Service:** Manages the communication flow between the bot and the Telegram API.


<img width="497" height="793" alt="image" src="https://github.com/user-attachments/assets/1915c016-b319-406a-8ddb-7d4b778037ed" />
