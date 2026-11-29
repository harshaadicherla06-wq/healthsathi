# HealthSathi — Voice-Based Healthcare Assistant

A beginner-friendly, mobile-responsive prototype for a multilingual healthcare assistance concept.

## Features
- English, Telugu and Hindi interface language selection
- Browser speech recognition (where supported) and speech output
- Voice command routing to appointment, reminder, hospital and prescription demo sections
- Appointment request preview (not a real booking)
- Medicine reminders saved in browser local storage
- Sample hospital entries clearly labelled as fictional
- Basic prescription phrase explanations with medical safety warnings
- Text alternatives and mobile-friendly layout
- No API keys or paid services required

## Run locally
1. Download or clone this repository.
2. Open `index.html` in Google Chrome.
3. For microphone access, use a secure context such as `http://localhost` or the deployed HTTPS GitHub Pages URL. Browser voice recognition support varies.
4. Select a language and try the microphone or service buttons.

## Publish free with GitHub Pages
1. Create a **public** GitHub repository named `healthsathi`.
2. Upload `index.html` and this `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site. The URL will look like `https://YOUR-USERNAME.github.io/healthsathi/`.

## Important limitations
- Voice recognition depends on browser/device support, microphone permission and often an internet connection.
- The demo uses browser speech services; it is not an offline speech engine.
- Reminders are saved locally in the current browser and are not a guaranteed background alarm or medical adherence system.
- Appointment requests are simulated. No clinic is contacted and no appointment is booked.
- Hospital entries are fictional examples, not live nearby search results.
- Prescription explanations are general examples only. The app does not diagnose, prescribe, or change treatment.
- Do not enter sensitive personal or medical information into this prototype.
- For emergencies in India, call 112 or seek immediate emergency care.

## Project status
Prototype for demonstration and evaluation. Production use would require validated clinical workflows, privacy/security review, reliable backend services, real provider integrations, and accessibility/usability testing.
