# FixHub Agent Guidelines

## 1. Stack & Constraints
- Vanilla HTML, CSS, and JavaScript only.
- No frameworks, bundlers, preprocessors, or build tools.
- Do not add external CSS libraries; keep only existing CDN icon/font links.

## 2. Folder Map
- Root (`/`): Login/register page (`index.html`, `style.css`, `script.js`, `script1.js`) and global dark-mode/i18n files.
- `Main/`: Main storefront/app (`index.html`), FixA chatbot (`chatbot*`), checkout, tracking, location, help, FAQ, bug report, and `img/` assets.
- `Main/Blog/`: 12 static article pages (`blog1.html`–`blog12.html`) sharing `style.css` and `script.js`.
- `Main/diagnosa/`: Device diagnostic flows (`hp`, `kamera`, `laptop`, `mouse`, `pc`), results (`hasil.html`), `diag-engine.js`, and `style.css`.
- `Main/teknisi/`: Technician directory and profile modal (`index.html`, `style.css`, `script.js`).

## 3. Protected Global Systems
- `darkmode.css` (`html.dark-mode` CSS filter inversion):
  - Keep `body` light-themed; use `.keep-color` on new elements that must not invert.
  - Preserve logo classes excluded from media revert (`.nav-logo`, `.logofh`, `.login-logo`) and double-inverted section/button hooks (`.hero`, `.banner`, `.login-tumpukan`, `footer`, `.diag-hero`, `.hasil-hero`, `.cta-card`, `.cb-nav`, `.login-btn`, `.sign-btn3`, `.home-btn`, `.btn-cta-primary`, `.btn-lanjut`).
- `darkmode.js`:
  - Load in `<head>` right after `darkmode.css` with correct relative path depth.
  - Preserve `localStorage` key `fixhub_darkmode`, checkbox selectors `#darkMode` / `.darkModeToggle`, and `window.toggleDarkMode`.
- `inject-darkmode.js`:
  - Node script that replaces `darkmode.css`/`darkmode.js` tags before `</head>` for every path in `htmlFiles`.
  - Keep `</head>` intact and update `htmlFiles` when adding/renaming pages (note: `Main/report-bug.html` is currently omitted).
- `i18n.js`:
  - Reads `localStorage['preferredLanguage']` (default `'id'`) and runs on `DOMContentLoaded` (loaded on root `index.html`, `Main/index.html`, `Main/chatbot-page.html`, `Main/teknisi/index.html`).
  - Updates `placeholder` on `<input>`/`<textarea>` with `[data-i18n]` only if a `placeholder` attribute exists, and sets `innerHTML` on all other `[data-i18n]` elements.
  - Preserve `[data-i18n]`, `placeholder`, `#langSelect`, and `changeLanguage(lang)`; add both `id` and `en` keys for new translatable text.

## 4. Verification Standard
- Check every UI change with `/browser` at `375px` and `1280px` widths.
- Require zero console errors and zero horizontal overflow (`scrollWidth <= clientWidth`).
