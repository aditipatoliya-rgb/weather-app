# Weather App

A simple web application to fetch and display current weather information for any city using the OpenWeatherMap API.

## Features
- Search for weather by city name
- Displays temperature, weather description, and icon
- Responsive and modern UI

## Project Structure
- `index.html`: Main HTML file for the app interface
- `styles.css`: Stylesheet for UI design
- `script.js`: JavaScript logic for fetching and displaying weather data

## How It Works
1. Enter a city name in the search box and click "Search".
2. The app uses the OpenWeatherMap Geocoding API to get latitude and longitude for the city.
3. It then fetches current weather data for those coordinates.
4. The weather information is displayed, including temperature (°C), description, and an icon.

## Setup & Usage
1. **Get an OpenWeatherMap API Key:**
   - Sign up at [OpenWeatherMap](https://openweathermap.org/) and generate an API key.
2. **Configure the API Key:**
   - Open `script.js` and replace `REPLACE WITH YOUR API KEY` with your actual API key.
3. **Run Locally:**
   - Place all files (`index.html`, `styles.css`, `script.js`) in the same directory.
   - Start a simple HTTP server in the directory (for example, using Python):
     ```bash
     python3 -m http.server 8000
     ```
   - Open your browser and go to `http://localhost:8000/index.html`

## Notes
- Make sure your API key is valid and has access to the required endpoints.
- The temperature is displayed in Celsius.
- For best results, use a modern browser.

## License
MIT License