# Flight Companion

A progressive web app for DJI Mini 5 Pro pilots. Designed to be saved to an iPhone home screen and work fully offline.

## Features

- **ND Filter Calculator** -- computes the ideal ND filter, shutter speed, and ISO for any shooting mode and lighting condition
- **Modes Reference** -- every shooting mode on the Mini 5 Pro with settings and tips
- **Pro Tips** -- 16 expert tips covering video, photo, and hyperlapse, filterable by category
- **Weather** -- live conditions from Open-Meteo with go/caution/no-go flight status
- **Golden Hour** -- sunrise, sunset, and golden hour times calculated from GPS
- **Pre-Flight Checklist** -- 17-item tap-to-complete checklist with progress tracking
- **Reference Tables** -- ND cheat sheet, camera specs, and recommended base settings

## Setup

No build step required. Serve the files with any static server:

```bash
npx serve .
```

Or open `index.html` directly in a browser.

### Install on iPhone

1. Open the URL in Safari
2. Tap the Share button
3. Tap "Add to Home Screen"
4. The app runs standalone with offline support

## Technical Details

- Single HTML file, no dependencies, no frameworks
- Pure CSS with automatic light/dark mode via `prefers-color-scheme`
- Service worker caches all assets for offline use
- Weather data fetched from Open-Meteo (free, no API key)
- Golden hour calculated locally using solar position equations
- Checklist state persisted in localStorage

## DJI Mini 5 Pro Specs Used

- Sensor: 1/1.3" CMOS, f/1.8 fixed aperture
- ND filter kit: ND8, ND16, ND32, ND64, ND128, ND256, ND512, ND1000
- Max wind: 24 mph (10.7 m/s)
- Video: 4K/60fps 10-bit, 4K/120fps slow motion
- ISO ranges vary by profile and resolution
