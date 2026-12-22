# HomeCal Feature Upgrade

1. Run `HOMECAL_FEATURE_MIGRATION.sql` once in Supabase SQL Editor.
2. Replace the root `index.html` in GitHub with this version and commit.
3. Wait for GitHub Pages to deploy, then refresh HomeCal.

Included:
- Personalized calorie-target estimate using Mifflin-St Jeor and activity level.
- Open Food Facts food/product search.
- UPC/EAN barcode lookup, camera scanner, and manual barcode fallback.
- Shared recipe builder with ingredient calories and serving count.
- Automatic workout calorie estimates with manual override.
- Nutrition Assistant planning screen.

Limitations:
- Food database coverage and nutrition data vary; verify label and serving size.
- Camera scanning requires HTTPS and camera permission. Manual barcode lookup remains available.
- The Nutrition Assistant screen is currently a placeholder, not a live ChatGPT integration. A Supabase Edge Function and server-side OpenAI API key are still required. Never put an OpenAI secret key in this HTML file.
- Workout calorie estimates are approximate.
