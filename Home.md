# Overview
The Weather App is a simple yet powerful web application that provides real-time weather information based on the user's current location. The app is built with HTML, CSS, and JavaScript and integrates with a weather API to fetch accurate and up-to-date weather data. The app is designed to be responsive, ensuring a smooth experience across various devices.
# Table of Contents
1. [Getting Started](https://github.com/Rahul2512002/Weather-App/wiki/_new#getting-started)
2. [Features](https://github.com/Rahul2512002/Weather-App/wiki/_new#features)
3. [Technical Details](https://github.com/Rahul2512002/Weather-App/wiki/_new#technical-details)
4. [API Integration](https://github.com/Rahul2512002/Weather-App/wiki/_new#api-integration)
5. [Project Structure](https://github.com/Rahul2512002/Weather-App/wiki/_new#project-structure)
6. [Contributing](https://github.com/Rahul2512002/Weather-App/wiki/_new#contributing)
7. [Future Enhancements](https://github.com/Rahul2512002/Weather-App/wiki/_new#future-enhancements)
8. [FAQs](https://github.com/Rahul2512002/Weather-App/wiki/_new#faqs)
# Getting Started
## Installation
To set up and run the Weather App locally:
1. Clone the Repository:

git clone https://github.com/Rahul2512002/Weather-App.git

2. Navigate to the Project Directory:

cd weather-app

3. Open the App: Open the index.html file in your preferred web browser:

open index.html

## Usage
Upon opening the app, users will be prompted to allow location access. If permission is granted, the app will automatically fetch the current weather information based on the user's location and display it on the screen.
# Features
* Real-Time Weather Data: Fetches current weather information, including temperature, humidity, wind speed, and conditions (e.g., clear, cloudy, rainy).
* Geolocation: Automatically detects the user's location and fetches relevant weather data.
* Responsive Design: The app is fully responsive and works smoothly on desktops, tablets, and mobile devices.
* Error Handling: Handles potential issues, such as location access denial or API failures, gracefully.
# Technical Details
## Core Technologies
* HTML: Structures the app's content and layout.
* CSS: Styles the app and ensures it is responsive across different screen sizes.
* JavaScript: Handles the app's interactivity, including fetching weather data via API, processing the data, and updating the UI.
## Geolocation
The app utilizes the browser's geolocation API to detect the user's current coordinates (latitude and longitude). Once the location is determined, the app uses these coordinates to fetch weather data from the external API.
