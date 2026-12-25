
# 🌤️ Real-Time Weather Forecast & Climate Telemetry App

A responsive weather dashboard built with React.js that provides real-time weather information and a 5-day forecast for cities worldwide.

Search for any city and explore current atmospheric conditions through a clean, intuitive interface.

## ✨ Features

- 🌍 **Global City Search** – Search for cities worldwide.
- 🌡️ **Live Temperature** – View current and feels-like temperatures.
- ☁️ **Weather Conditions** – Dynamic weather icons and condition descriptions.
- 💧 **Humidity Monitoring** – Track atmospheric humidity.
- 🌬️ **Wind Telemetry** – View wind speed and direction.
- 🌡️ **Atmospheric Pressure** – Monitor air pressure.
- 🌧️ **Precipitation Data** – View precipitation information and probability.
- 🌅 **Sunrise & Sunset** – Display daily sunrise and sunset timings.
- 📅 **5-Day Forecast** – Explore upcoming weather conditions and temperature ranges.
- ⏳ **Loading States** – Visual feedback while fetching data.
- ⚠️ **Error Handling** – Handle invalid city searches and network errors.
- 📱 **Responsive Design** – Adapted for desktop and mobile screens.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and responsive layouts |
| JavaScript (ES6+) | Application logic |
| React.js | Component-based UI |
| Vite | Development server and build tool |
| Lucide React | Icons |
| Open-Meteo API | Weather data |
| Open-Meteo Geocoding API | City search and coordinates |

## 🌐 APIs Used

This application uses Open-Meteo APIs.

**1. Geocoding API**

https://geocoding-api.open-meteo.com/v1/search

Used to retrieve geographical coordinates from city names.

**2. Weather Forecast API**

https://api.open-meteo.com/v1/forecast

Used to retrieve current weather conditions and forecast data.

No API key is required for the endpoints used in this project.

## 📂 Project Structure

```text
weather-telemetry-app/
│
├── src/
│   ├── App.jsx
│   ├── main.jsx
│   └── styles.css
│
├── index.html
├── package.json
├── package-lock.json
├── .gitignore
└── README.md
```

## 🚀 Getting Started

Follow these steps to run the project locally.

### Prerequisites

- Node.js
- npm
- Git

### Installation

**1. Clone the repository**

```bash
git clone YOUR_REPOSITORY_URL
```

**2. Navigate to the project directory**

```bash
cd weather-telemetry-app
```

**3. Install dependencies**

```bash
npm install
```

**4. Start the development server**

```bash
npm run dev
```

**5. Open the local URL**

Vite will provide a local development URL, usually:

```text
http://localhost:5173/
```

## 📸 Screenshots

Screenshots of the application will be added here.

## 🔮 Future Improvements

- Celsius and Fahrenheit conversion.
- Favourite cities and search history.
- Interactive weather visualization charts.
- Extended weather forecasts.
- Weather-based dynamic backgrounds.

## 👩‍💻 Author

**Saundarya Jha**

BCA Student | Frontend Developer

---

If you find this project useful, consider giving it a star!
