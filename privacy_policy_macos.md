# Privacy Policy

Last updated: 13 Dec 2026

## Introduction

Welcome to **MeteoDot**. We respect your privacy and are committed to protecting your personal data. This Privacy Policy explains what information MeteoDot processes when you use the macOS application and its desktop widgets, why it is processed, and what choices you have.

MeteoDot does not require user accounts, does not display advertisements, and does not track you across apps or websites.

## Data We Process

1. **Location Data**:
   - **Device Location (Optional)**: With your permission via macOS Location Services, MeteoDot reads your Mac's geographic coordinates (latitude and longitude) to show weather forecasts, precipitation radar imagery, and the name of your current place.
   - **Selected Cities**: If you choose a city manually without granting location permission, MeteoDot uses the coordinates of that selected city instead.

2. **Usage Data and Installation Identifiers**:
   - We collect anonymous usage telemetry through Google Firebase Analytics (and Google Analytics Measurement Protocol for periodic desktop widget refreshes). This includes:
     - App opens, forecast refreshes, and active desktop widget types (hourly, daily, radar)
     - App version and macOS version
     - Coarse geographic region (country/region level derived by Google Analytics)
     - A random installation identifier (`appInstanceId` / Firebase Installation ID) used solely to aggregate anonymous analytics
   - None of this data is linked to your personal identity, and none of it is used for advertising or tracking.

3. **Local Preferences and Cache**:
   - Your selected place, favorite cities, display preferences (temperature, precipitation, and wind units, 12h/24h clock, day/night forecast mode, weather provider, radar style and zoom, window size), and cached forecast/radar frames are stored locally on your Mac so the app and its desktop widgets stay in sync and load quickly.

## How We Use Your Data

- **Location Data**: Solely to request weather forecasts, precipitation radar maps, and place names for your current or selected location.
- **Usage Data**: To understand whether app features and desktop widgets work reliably, diagnose issues, and guide future improvements.
- **Local Preferences and Cache**: To remember your settings on your Mac and avoid redundant network requests.

## Third-Party Services

To deliver forecasts, radar maps, geocoding, and anonymous analytics, MeteoDot connects directly to the following third-party services:

1. **Open-Meteo**: Used to retrieve weather forecasts and search for city names and coordinates. Open-Meteo's terms and privacy information are available at [https://open-meteo.com/en/terms](https://open-meteo.com/en/terms).
2. **Norwegian Meteorological Institute (MET Norway)**: Used as an alternative weather forecast provider. Their privacy policy is available at [https://www.met.no/en/About-us/privacy](https://www.met.no/en/About-us/privacy).
3. **RainViewer**: Used to retrieve precipitation radar timestamps and radar map tiles. Their privacy policy is available at [https://www.rainviewer.com/privacy-policy.html](https://www.rainviewer.com/privacy-policy.html).
4. **CARTO**: Used to load map basemap tiles for the rain radar view and desktop widget. Their privacy policy is available at [https://carto.com/privacy/](https://carto.com/privacy/).
5. **Apple Location Services and Geocoding (`CoreLocation`)**: Used on macOS when you grant location permission and to resolve geographic coordinates into place names. Apple's privacy policy is available at [https://www.apple.com/legal/privacy/](https://www.apple.com/legal/privacy/).
6. **Google Firebase Analytics / Google Analytics**: Used for anonymous app and widget usage statistics. Google's privacy policy is available at [https://policies.google.com/privacy](https://policies.google.com/privacy).

## Data Storage and Security

- **On Your Mac**: Favorite cities, settings, and cached weather/radar data remain stored locally on your device and are not uploaded to any server operated by us.
- **Encrypted Transit**: All requests made by MeteoDot and its desktop widgets to third-party providers use encrypted HTTPS connections.
- **Analytics Retention**: Anonymous analytics data processed by Google Firebase Analytics is stored on Google's servers in accordance with Google's privacy policy.

## Your Choices and Controls

- **Location Permission**: You can use MeteoDot without granting location access by searching for a city manually. You can grant or revoke location permission at any time in macOS **System Settings → Privacy & Security → Location Services**.
- **Favorites and Settings**: You can add or remove favorite cities and change all preferences directly inside the app.
- **Removing Local Data**: Uninstalling MeteoDot and removing its local application container/preferences deletes all locally stored cities, settings, and cached forecasts from your Mac.

## Children's Privacy

MeteoDot does not knowingly collect personally identifiable information from children under 13. If you are a parent or guardian and believe personal information has been provided to us, please contact us so we can take appropriate action.

## Changes to This Privacy Policy

We may update this Privacy Policy from time to time. Any changes will be posted on this page with an updated "Last updated" date.

## Contact Us

If you have any questions about this Privacy Policy, please contact us at:

weatherapp2@outlook.com

## Consent

By using MeteoDot, you acknowledge this Privacy Policy.
