
# UniRide Ghana – Student Car Rentals Landing Page

Marketing/front-door site for a Ghana-focused student car rental service. Includes interactive fleet filtering and an instant quote calculator with automatic student discount messaging.

## Project structure
- `index.html` – page layout, sections, and booking form.
- `style.css` – visual system (dark theme, green/gold accents), responsive rules.
- `script.js` – fleet data, filters, booking prefill, and quote calculation logic.

## Run locally
1) Open `C:\Users\user\OneDrive\Desktop\campus N\index.html` in any modern browser, or\n2) Serve the folder (optional) with a simple static server such as `npx serve .` from the project root.

## Customization tips
- Update fleet inventory in `script.js` (`fleet` array) to change car types, campuses, or pricing.
- Tweak brand colors or typography in `style.css` under the `:root` variables.
- Replace placeholder contact info (WhatsApp/phone/email) in `index.html` → `#contact` section.
- Connect the booking form to your backend by handling the `bookingForm` submit in `script.js` (currently only computes a quote).

## Notes
- Default dates auto-fill to tomorrow through two days later for quick quoting.
- Pricing copy and discounts are student-specific; adjust text if broadening the audience.
