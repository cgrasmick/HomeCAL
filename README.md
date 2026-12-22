# HomeCal MVP

A mobile-first, browser-based prototype with five sections: Today, Food, Workouts, Progress, and Profile. This is the latest prototype update; the proposed AI Nutrition Assistant and Supabase authentication/cloud database are not connected yet.

## Run it
Open `index.html` in a modern browser, or serve this folder with any static web host.

## Initial profile setup
- Cody starts at 226 lb, with a 200 lb goal. The prototype calorie target remains a placeholder and should be reviewed before relying on it.
- Wife profile fields are left blank for first-time setup.

## Current capabilities
- Separate Cody/Wife profile records on one browser
- Daily food and workout logs
- Starter generic food estimates and editable manual entries
- Shared food and workout libraries
- Daily calorie balance and basic weigh-in history
- Data persists in this browser using localStorage

## Important limitations
This is an MVP prototype, not a deployed production service. Data is stored only in the current browser/device. It does not yet provide separate logins, cloud sync, secure household sharing, barcode scanning, restaurant nutrition integrations, AI photo/recipe analysis, or robust calorie-target calculations. Those require backend services and integrations.
