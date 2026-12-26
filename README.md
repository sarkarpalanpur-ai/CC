# GSRTC Casual Contract (CC) Charge Calculator

Standalone **GSRTC Casual Contract (CC) Charge Calculator** (effective from **01-01-2027**) built with plain HTML, CSS, and JavaScript — no backend or database required.

**Made by:** DEPO MANAGER SURAT CITY

## Files Needed for GitHub Pages

To host this app directly on GitHub Pages, include these files in your repository root:

- `index.html` (complete standalone calculator)
- `.nojekyll` (ensures static files and asset folders are served as-is)
- `src/assets/images/surat_gsrtc_city_bus_1798278569685.jpg` (Surat City GSRTC Bus banner image)

## How to Publish on GitHub Pages

1. Push this repository to GitHub (or upload the files listed above).
2. Open your repository on GitHub and go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose branch `main` and folder `/ (root)`, then click **Save**.
5. Your calculator will be live at `https://<your-username>.github.io/<repo-name>/`.

## Notes

- Supports all 9 GSRTC bus types (`Mini`, `Express`, `Gujarat Nagari`, `Luxury / Non-AC Sleeper`, `Electric AC Bus`, `Double Decker Electric AC`, `AC Seater`, `Volvo Seater 43`, `Volvo Seater 47`) for both **Individual** and **Organization** categories.
- Includes automatic overtime calculation after 10 hours (configurable in Settings), direct **A4 PDF download**, and **Print (A4)** support.
- The hourly time-charge slab calculation is clearly labeled inside the app as an **assumed method** and can be edited in Settings if official circular rules differ.
