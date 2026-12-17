# ENGEL AGENCY — Interactive Frontend Prototype

This is a **frontend-only prototype** built with HTML5, CSS3 and vanilla JavaScript.
It is intended for client presentation and design approval before the production PHP/MySQL build.

## Requirements

- A local web server (XAMPP recommended)
- A modern browser (Chrome, Firefox, Edge, Safari)

## Run Locally with XAMPP (Windows)

1. Install **XAMPP** from https://www.apachefriends.org/
2. Copy the `engel-agency-prototype` folder into:
   `C:\xampp\htdocs\engel-agency-prototype`
3. Open the XAMPP Control Panel and start **Apache**.
4. In your browser, open:
   `http://localhost/engel-agency-prototype/`
5. The homepage loads. Navigate using the header menu.

### macOS / Linux
Place the folder in your web root (e.g. `/var/www/html/`) and access via `http://localhost/engel-agency-prototype/`.

## Project Structure

See the directory tree in the development brief. Key folders:
- `pages/` — public website pages
- `admin-demo/` — demonstration admin dashboard
- `assets/css/` — modular stylesheets (design tokens in `variables.css`)
- `assets/js/` — modular scripts (translations in `language.js`)
- `assets/images/` — replace placeholder URLs with licensed local assets

## Language Switching

- English (default) and French are available via the header language switcher.
- Preference is stored in `localStorage` under `engel_language`.
- All UI strings are in `assets/js/language.js`.

## Demo Data

- Enquiries submitted through any form are saved to `localStorage` under `engel_demo_enquiries`.
- Open the admin demo at `admin-demo/login.html` (credentials prefilled) to view them.
- Use **Reset Demo Data** in the dashboard to restore sample entries.

## Important Notes

- **No backend.** Forms do not transmit data anywhere.
- **Images** are currently loaded from Unsplash as placeholders. Replace with licensed company assets before approval.
- **The logo** is a placeholder mark. Replace with the official `assets/images/brand/engel-logo.svg`.
- See `PROTOTYPE_LIMITATIONS.md` for a full list of demonstration-only behaviours.