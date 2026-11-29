SENSORX — UPDATED BIOMEDICAL SENSOR CALIBRATION

Contents:
- index.html: responsive app with strengthened validation and calculations
- manifest.webmanifest: PWA metadata with 192px and 512px icons
- sw.js: versioned app-shell cache, old-cache cleanup, offline navigation fallback
- icons/: app icons

Deploy:
1. Extract this ZIP.
2. Upload all files and the icons folder to the root of your GitHub Pages repository.
3. Commit the changes.
4. Open the HTTPS GitHub Pages URL in Chrome.
5. Use Chrome menu > Install app when available, or Add to Home screen.

QA fixes:
- Error sweep now reports relative error as undefined if a zero reference value is encountered.
- Taylor inputs are checked for empty/non-finite values.
- Jacobian inputs are validated; scale-aware singularity detection and a condition warning were added.
- MCU operation counts must be whole numbers; rate and energy inputs are validated.
- PWA manifest now includes app icons.
- Service worker now updates its cache version, removes old SensorX caches and provides an offline navigation fallback.

Scientific note:
This is an educational modeling tool. The PPT benchmark values are presentation-reported, not experimental validation.
