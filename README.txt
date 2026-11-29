SENSORX — BIOMEDICAL SENSOR CALIBRATION

Files:
- index.html: complete responsive app
- manifest.webmanifest and sw.js: Progressive Web App support

Run on web:
1. Upload the folder to an HTTPS static host (for example GitHub Pages, Netlify, or any HTTPS web server).
2. Open the hosted index.html URL.

Install on Android:
1. Open the hosted URL in Chrome.
2. Use the browser menu > Install app / Add to Home screen.
3. The app can then launch in a standalone app window.

For local preview, open index.html in a modern browser. PWA installation and offline caching require HTTPS or localhost.

Calculations:
- Taylor module uses exact derivatives for the included exponential, reciprocal, and quadratic polynomial functions.
- Jacobian module calculates the inverse of a user-entered 2x2 sensitivity matrix.
- Error sweep compares Taylor approximations with the selected exact model.
- MCU module estimates operation and energy totals from user-provided assumptions.

Scientific scope:
The reference PPT reports benchmark values including 12.3%, 0.34%, 36x, 0.022 K, and 7 vs 10 FLOPs. These are shown as presentation-reported reference figures, not as independently verified experimental results. The PPT's equation objects were not fully represented in extracted text; editable generic sensor models are used for the live calculators.
