### NanoLink Pro
A full-stack web application designed to shorten long URLs into concise, manageable links with advanced enterprise features. Built using Python (Flask) for the backend and HTML/Tailwind CSS for the frontend, utilizing a high-performance modular architecture.

### Project Overview
This application provides a professional interface for generating short links, tracking analytics, and managing bulk requests. It features a modern, responsive design, a comprehensive dashboard for monitoring expiring links, and detailed traffic analysis for every shortened URL.

### Key Features
Smart URL Redirection: Instantly redirects short codes to the original destination URL.

Time-Based Expiration: Allows users to set specific expiration times (days, hours, seconds) for temporary links.

Traffic Analytics: Tracks click counts and timestamps, displaying the last 5 access events for every link.

Bulk Processing: Supports CSV file uploads to generate multiple short links simultaneously.

Dashboard Warnings: Automatically flags links that are expiring within the next 7 days.

QR Code Generation: Instantly generates downloadable QR codes for every shortened link.

Responsive UI: A clean, mobile-friendly interface built with Tailwind CSS.

### Technical Stack
Language: Python 3.x

Framework: Flask

Frontend: HTML5, Tailwind CSS

Storage: In-Memory Dictionary (Non-persistent)

Architecture: Service-Oriented (Modular)

### Installation and Setup
Follow these steps to set up the project locally on your machine.

1. Prerequisites
Ensure you have Python installed on your system. You can verify this by running python --version in your terminal.

2. Install Dependencies
Open your terminal or command prompt and install the required Flask libraries:

Bash

pip install flask
3. Project Structure
Plaintext

NanoLink_Pro/
│
├── app.py              # Main application logic
├── service.py          # Central service controller
├── utils.py            # Utility functions (code generation)
├── Features/
    └── expiration.py   # Expiration logic manager
        analytics.py    # Analytics tracking system
        bulk.py         # CSV processing module
└── templates/          # Frontend directory
    └── index.html      # User Interface file
Usage
Navigate to the project directory in your terminal.

Run the application using the following command:

Bash

python app.py
The terminal will display a local server address (usually http://127.0.0.1:5000).

Open your web browser and navigate to that address.

To Shorten: Paste a URL, set optional expiration, and click "Shorten URL".

To View Analytics: Enter a short code in the "Link Analytics" section.

To Bulk Shorten: Paste CSV data in the "Bulk Shortening" section.

### Troubleshooting
Template Not Found: Ensure your index.html file is located inside a folder named exactly templates.

Data Reset: This application uses in-memory storage. All links and analytics data will be cleared if the application server is stopped or restarted.

CSV Errors: When using bulk upload, ensure your CSV follows the format: URL, Days, Hours, Seconds, CustomCode, CustomDomain.

Author
Developed by 
Hetvee Mehta