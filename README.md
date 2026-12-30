# BreatheSafe

BreatheSafe is a browser-based environmental awareness prototype that helps users keep track of selected environmental conditions, record possible triggers, and receive alerts based on personal comfort settings.

The project was built with **HTML, CSS, and vanilla JavaScript**. It uses the Open-Meteo APIs to retrieve current weather and PM2.5 air-quality data for supported cities in Ghana.

## Features

- **Environment overview:** Displays current temperature, weather conditions, and PM2.5 readings when the external data services are available.
- **Personal comfort settings:** Lets users set a preferred minimum temperature, choose how large a temperature drop should trigger an alert, and select environmental triggers.
- **Alerts:** Checks temperature and PM2.5 values against the user's settings and records alerts in an alert history.
- **Inside and outside modes:** Uses different sound patterns for indoor and outdoor alerts. Supported mobile browsers may also vibrate.
- **Trigger logging:** Lets users manually record cold air, dust, smoke, strong scents, pet dander, and pollen.
- **Reports:** Summarises logged triggers and alerts over the last 7 or 14 days.
- **Night Monitor demo:** Includes a simulated room-temperature control for demonstrating low-temperature alerts.
- **Demo lab:** Allows users to simulate cold conditions, dusty air, and strong scents.
- **Profile settings:** Supports editing preferences and adding a profile picture or a custom alert sound.

## How it works

1. The user creates a local profile and selects a supported city and personal comfort settings.
2. BreatheSafe requests current temperature and weather information from the Open-Meteo Forecast API.
3. It requests PM2.5 information from the Open-Meteo Air Quality API.
4. The app compares available readings with the user's configured thresholds and selected triggers.
5. Alerts and manually logged trigger reports are saved in the browser's local storage.

The app currently supports Accra, Aburi, Kumasi, Takoradi, Cape Coast, and Tamale.

## Run locally

No package installation or build step is required.

1. Clone this repository:
   ```bash
   git clone https://github.com/Phyron-gif/Synthesis_project.git
   cd Synthesis_project
   ```
2. Open the project folder in your code editor.
3. Serve the folder with a local static server, such as the VS Code Live Server extension.
4. Open the local address provided by the server in your browser.

The application entry point is `index.html`. Its JavaScript logic is in `script.js`, and its styling is in `style.css`.

An internet connection is needed for live Open-Meteo readings. If the data request fails, the app indicates that it is offline or that readings are unavailable.

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- Browser Local Storage
- Web Audio API
- Vibration API (where supported)
- Open-Meteo Forecast API
- Open-Meteo Air Quality API

## Important limitations

BreatheSafe is a prototype for environmental awareness and personal trigger logging. It is **not a medical device** and does not diagnose asthma, predict asthma attacks, or replace professional medical advice.

- Temperature and PM2.5 readings come from external city-level APIs; they are not measurements from sensors inside the user's home.
- Strong scents are not detected by a physical sensor. The app displays manually reported scents or a simulated demo condition.
- Night Monitor uses a simulated temperature slider, not a connected room sensor.
- User profiles, preferences, alerts, and reports are stored locally in the browser. There is no backend, cloud account, or cross-device synchronisation.
- Monitoring runs while the app page is open. It is not a background monitoring service.

## Project structure

```text
Synthesis_project/
├── index.html   # Application interface
├── script.js    # Application logic and alert handling
├── style.css    # Layout and visual styling
└── README.md    # Project documentation
```
