# Weather App

A lightweight, multi-page weather web application built with vanilla HTML, CSS, and JavaScript. It uses the [OpenWeatherMap API](https://openweathermap.org/) to display live weather conditions, forecasts for your current location, city search results, and a customizable world weather dashboard.

## Features

- **Current Location Weather (`index.html`)**
  - Detects your location automatically via the browser Geolocation API and reverse-geocodes it to a city name.
  - Displays current temperature (°C), weather description, humidity, "feels like" temperature, and today's min/max temperatures.
  - Shows a multi-day forecast grouped by date from OpenWeatherMap's 5-day forecast endpoint.
- **City Search (`search.html`)**
  - Look up current weather by city name (optionally with state or country).
  - Shows temperature, wind speed (`m/s`), atmospheric pressure (`hPa`), humidity (`%`), and local sunrise/sunset times.
- **World Cities (`world.html`)**
  - Preloaded with London, Paris, New York, Mumbai, and Tokyo.
  - Displays the current date and lets you add additional cities using the **+** button and search panel.
- **Dynamic Weather Icons**
  - Maps weather conditions (clear, rain, clouds/smoke, snow, mist/fog, haze, thunderstorm) to local icon assets in `img/`.

## Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript (Fetch API, Geolocation API)
- **Icons:** [Font Awesome 6.4.0](https://fontawesome.com/) (loaded via CDN)
- **Weather Data:** [OpenWeatherMap API](https://openweathermap.org/api)
  - [Reverse Geocoding API](https://openweathermap.org/api/geocoding-api) — converts coordinates to a city name
  - [Current Weather Data API](https://openweathermap.org/current) — powers the Search and World pages
  - [5-Day / 3-Hour Forecast API](https://openweathermap.org/forecast5) — powers the Home page and forecast

## Project Structure

```text
weather-main/
├── index.html          # Home page (current location & multi-day forecast)
├── search.html         # Search weather by city, state, or country
├── world.html          # World cities dashboard with add-city panel
├── css/
│   ├── style.css       # Styles for index.html
│   ├── search.css      # Styles for search.html
│   └── world.css       # Styles for world.html
├── js/
│   ├── main.js         # Geolocation, current weather, and forecast logic
│   ├── search.js       # City search logic
│   └── world.js        # Default cities and add-city logic
├── img/                # Weather icons and app favicon
└── README.md
```

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Edge, Firefox, Safari)
- An internet connection (for OpenWeatherMap API requests and Font Awesome icons)
- An [OpenWeatherMap API key](https://home.openweathermap.org/api_keys) (recommended — the free tier works)

### 1. Configure Your API Key

Update the `apiKey` variable at line 1 of each JavaScript file with your own OpenWeatherMap key:

- `js/main.js`
- `js/search.js`
- `js/world.js`

```javascript
let apiKey = "YOUR_OPENWEATHERMAP_API_KEY";
```

> **Note:** Client-side API keys are visible to anyone viewing the page source. Avoid committing private or paid keys to a public repository.

### 2. Run the App Locally

No build step or package installation is required.

#### Option A: Local HTTP server (recommended)

Browsers may block geolocation on `file://` URLs. Serving the folder over `http://localhost` ensures location detection works reliably:

```powershell
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000) in your browser and allow location access when prompted.

*(Alternatively, use the **Live Server** extension in VS Code: right-click `index.html` → **Open with Live Server**.)*

#### Option B: Open directly

Double-click `index.html` to open it in your browser. If geolocation is blocked, use the **Search** or **World** tabs via the bottom navigation bar.

## Usage

Use the bottom navigation bar to switch between views:

1. **Location Arrow (`index.html`)** — View live weather and multi-day forecast for your current location.
2. **Magnifying Glass (`search.html`)** — Type a city name and press **Enter** to view detailed current weather metrics.
3. **Globe (`world.html`)** — Browse preset world cities, or click the **+** button, type a city name, and press **Enter** to add it to the list.

## Troubleshooting

- **"Please turn on your location and refresh the page"** — Grant location permissions for the site in your browser settings, and serve the app over `http://localhost` instead of opening it via `file://`.
- **Weather data doesn't load or cities show "not found"** — Check the browser DevTools Console for HTTP `401` (invalid/inactive API key) or `429` (rate limit exceeded) responses. Newly created OpenWeatherMap keys can take a short while to activate.
- **Added cities disappear after refresh** — Cities added on `world.html` are stored only in memory for the current session and reset on reload.
- **Thunderstorm icon error on home page** — If `index.html` hits a thunderstorm condition, `js/main.js` checks `data.weather[0].main` instead of `data.list[0].weather[0].main`, which can throw a console error.
- **Icons missing** — Ensure you are online so the Font Awesome CDN stylesheet loads properly.
