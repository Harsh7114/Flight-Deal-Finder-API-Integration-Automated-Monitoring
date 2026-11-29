# ✈️ Flight Deal Finder – API Integration & Automated Monitoring

A Python-based flight deal monitoring application that searches for affordable flight tickets, tracks prices, and sends notifications when flights are available below a specified target price.

This project was developed as part of **Day 39 of Angela Yu's 100 Days of Code: The Complete Python Pro Bootcamp**.

## 🚀 Project Overview

Finding affordable flight tickets can be time-consuming. This project automates the process by integrating external APIs to search for flights, retrieve destination information, monitor ticket prices, and notify users when suitable deals are found.

The application checks flight prices against predefined target prices and helps identify opportunities to book flights at lower costs.

## ✨ Features

- **Flight Search:** Search for available flights using the Amadeus Flight Offers API.
- **Destination Management:** Retrieve and manage airport IATA codes for destination cities.
- **Price Monitoring:** Compare current flight prices against predefined target prices.
- **Automated Tracking:** Maintain historical flight price information using JSON storage.
- **Deal Notifications:** Send notifications when flight prices meet the specified target.
- **API Integration:** Connect multiple external APIs to automate flight deal discovery.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core application development |
| Amadeus API | Flight search and pricing |
| Sheety API | Google Sheets integration |
| Requests | HTTP requests and API communication |
| JSON | Data storage and price history |
| Twilio API | SMS notifications (if configured) |

## 📂 Project Structure

```text
Flight-Deal-Finder-API-Integration-Automated-Monitoring/
│
├── main.py
├── data_manager.py
├── flight_data.py
├── flight_search.py
├── notification_manager.py
├── price_tracker.py
├── price_history.json
├── .gitignore
└── README.md
```

## ⚙️ How It Works

1. Retrieve destination details and target prices from the configured data source.
2. Search for available flights using the Amadeus API.
3. Extract flight information, including prices, departure details, and destination information.
4. Compare current flight prices with the predefined target prices.
5. Track flight prices and maintain historical records.
6. Send notifications when a flight deal satisfies the target price conditions.

## 🔧 Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/Harsh7114/Flight-Deal-Finder-API-Integration-Automated-Monitoring.git

cd Flight-Deal-Finder-API-Integration-Automated-Monitoring
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**Windows:**
```bash
.venv\Scripts\activate
```

**macOS/Linux:**
```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install requests
```

Install any additional dependencies required by your implementation.

### 4. Configure API credentials

Create a `.env` file or configure the credentials according to your existing Python implementation.

Required credentials may include:

- Amadeus API Key
- Amadeus API Secret
- Sheety API credentials or endpoint
- Twilio Account SID and Auth Token (if using Twilio)

**Important:** Never upload API keys, authentication tokens, or other sensitive credentials to GitHub.

### 5. Run the application

```bash
python main.py
```

## 📚 Key Learning Outcomes

Through this project, I gained practical experience with:

- Working with third-party REST APIs.
- Making HTTP GET and POST requests using Python.
- Handling JSON responses and extracting relevant information.
- Implementing object-oriented programming principles.
- Managing API authentication and credentials.
- Working with external data sources.
- Automating real-world tasks using Python.
- Implementing modular and reusable Python code.

## 🔮 Future Improvements

- Implement scheduled flight price monitoring.
- Add a web dashboard to visualize historical price trends.
- Support multiple departure airports.
- Add email and WhatsApp notifications.
- Improve error handling and API rate-limit management.
- Deploy the application to a cloud platform.

## 👨‍💻 Author

**Harsh Ranjan**

Computer Science and Engineering (Data Science)  
RNS Institute of Technology, Bengaluru

- GitHub: [@Harsh7114](https://github.com/Harsh7114)
- Project: [Flight Deal Finder](https://github.com/Harsh7114/Flight-Deal-Finder-API-Integration-Automated-Monitoring)

---

⭐ If you find this project interesting, feel free to explore the repository!