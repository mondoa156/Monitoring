# Vitaliy Monitor — Safari web app prototype

## Important safety limitation
This is an experimental visual frame-change detector only. It is NOT a breathing monitor, medical device, SIDS monitor, or substitute for safe-sleep practices and direct supervision. It cannot reliably identify breathing or respiratory pauses. Do not rely on it to determine whether a baby is safe.

## Deploy without a Mac
1. Create a GitHub account at https://github.com if needed.
2. Create a new public repository named `vitaliy-monitor` (public is simplest for GitHub Pages).
3. Upload `index.html`, `manifest.webmanifest`, and `sw.js` from this folder to the repository root.
4. In repository Settings → Pages, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
5. Wait for the Pages URL, typically `https://YOUR-USERNAME.github.io/vitaliy-monitor/`.
6. Open that HTTPS URL in Safari on the dedicated iPhone.
7. Tap Share → Add to Home Screen → Add.
8. Launch from the Home Screen, tap Start camera, and allow camera access.

Camera access requires HTTPS. Do not use a plain `http://` address.

## iPhone setup
- Use the rear camera and a secure mount outside the crib, away from the baby.
- Connect to power; avoid overheating and keep the phone/charger/cable out of reach.
- Keep the app in the foreground with the display awake. iOS may suspend camera processing when the screen locks, app is backgrounded, or Safari is interrupted.
- Turn off Focus/silent settings only if you have separately tested the desired sound behavior. iOS browser alarms are not guaranteed to override silent mode or deliver notifications when suspended.
- Test the camera, alarm, and connection repeatedly while an adult is present. Never use this prototype as an unattended safety system.

## How it works
The page requests the rear camera using `getUserMedia`, downsamples frames to 160×90, and compares consecutive frames. A configurable image-change threshold updates the last-change timer. This is a crude image-difference heuristic; it is vulnerable to lighting changes, camera noise, shadows, and subtle movements. The three-second threshold is a user-configurable stillness timer, not a clinically meaningful threshold.


## Torch control
The updated prototype offers a rear-camera torch ON/OFF control only when the browser exposes the `torch` media-track capability. iOS Safari support varies by device and OS version. iOS Safari does not provide a reliable public API for continuously adjusting LED torch intensity, so no genuine intensity slider is offered. Avoid pointing the LED directly at a baby; prefer indirect room lighting.


## Version 3 — movement graph
A rolling 60-second line graph displays relative frame-difference intensity. The dashboard also reports detector threshold-crossing events in the last second and last 10 seconds. These metrics describe changes in camera pixels only; they are not validated measures of the baby's physical movement, breathing, or health. Camera noise, lighting, shadows, compression, and camera movement can affect the readings.
