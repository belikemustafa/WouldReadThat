# Would Read That — Curated Literary Archive

A dark-editorial book discovery studio and personal reading shelf powered by a built-in curated vault, live **Open Library** search, **Wikipedia** metadata/cover hydration, and optional **Google Gemini** search grounding.

**Live App:** [https://wouldreadthat.pages.dev](https://wouldreadthat.pages.dev)

---

## Features & Highlights

- **Hybrid Literary Catalogue**: Combines an instant built-in vault of 50 curated books with live Open Library search and subject queries, Wikipedia REST summary/cover fallback, and 12-hour `localStorage` response caching—no API key required to browse.
- **Editorial Spotlight & Curated Shelves**: Featured literary spotlight carousel and five curated collections on Home (*Prize-Winning Literature*, *Most Read Fiction*, *Sci-Fi & Speculative Masterworks*, *Philosophy, History & Biography*, and *Enduring World Classics*).
- **10-Control Book Filter Studio**:
  - **Form & Language**: All Books, Fiction, Non-Fiction, Classics, Poetry & Essays, and Graphic Novels, plus *All Languages* or 12 specific language filters.
  - **Genres, Themes & Moods, Authors, and Publishers**: Multi-select chips with independent **`AND` / `OR`** match-logic toggles, tap-again deselect, author autocomplete, and custom publisher entry.
  - **Separate Rating Thresholds**: Dedicated minimum rating filters for **Goodreads** and **StoryGraph**.
  - **Era, Prizes & Editions**: Preset eras or custom year range (`1400–2026`), literary honors (*Booker Prize*, *Pulitzer Fiction*, *Nobel Laureates*, *Hugo & Nebula*), max page-count slider, and edition access (*Free Public Domain*, *Borrowable eBook*, *Searchable Full Text*).
  - **Active Filter Chips & Sorting**: Tap any active chip to remove a filter immediately, and sort by Popularity, Goodreads, StoryGraph, Publication Year (Newest/Oldest), Page Count, or Title.
- **Literary Dossier & Reading Room**: Detailed book modal with estimated reading time, subjects, publishers, Goodreads/StoryGraph search links, and a **Reading Room** modal for opening excerpts and Open Library edition links.
- **Personal Reading Shelf & Local Member Accounts**: Save books, filter between *To Read* and *Finished*, export/import your shelf as JSON, and optionally create local member accounts with salted `SHA-256` password hashing (`crypto.subtle`).
- **Studio Appearance**: Switch between 3 dark surfaces (*Abyssal Carbon*, *Midnight Slate*, *Pure Obsidian*) and 5 formal accents (*Royal Gold*, *Silver Nitrate*, *Deep Teal*, *Oxblood Noir*, *Midnight Pine*).
- **Optional Gemini AI Enhancement**: Bring your own Google Gemini API key in Studio Settings (`gemini-2.5-flash` with Google Search grounding) for natural-language **AI Discover** queries and Goodreads/StoryGraph/prize verification.

---

## Mobile & Phone Compatibility

Designed for both desktop and mobile browsers (covering 360px–430px phone screens and tablets with responsive breakpoints at `1120px`, `768px`, and `480px`):

- **Phone-First Navigation & Sheets**: Replaces the top desktop nav with a floating bottom dock (*Home*, *Filters*, *Search*, *Shelf*) and converts filter popovers into smooth slide-up bottom sheets with drag handles and touch-friendly tap targets.
- **Notch & Gesture Safe-Area Insets**: Uses `viewport-fit=cover` and `env(safe-area-inset-*)` across the header, main shell, bottom dock, modals, and toasts.
- **Virtual Keyboard & Viewport Stability**:
  - Sets `interactive-widget=overlays-content` in the viewport meta tag so the soft keyboard overlays content instead of resizing the layout.
  - Locks `--stable-vh` to width changes (`initMobileKeyboardStability()` in `app.js`), preventing screen jumping when mobile browser chrome or keyboards open and close, and restores scroll position cleanly on `focusout`.
  - Applies `kb-open` body state to hide the floating bottom dock and reposition toasts while typing.
  - Enforces `16px` minimum font size on text inputs, textareas, and selects under `@media (max-width: 768px), (pointer: coarse)` to prevent iOS Safari auto-zoom on focus.

---

## Tech Stack

- **Frontend**: Vanilla HTML5, CSS3 (custom properties, CSS Grid/Flexbox), and modular ES6+ JavaScript (`index.html`, `style.css`, `config.js`, `api.js`, `app.js`)
- **APIs & Data**: Open Library Search/Works/Covers APIs, Wikipedia REST Summary API, optional Google Gemini API (`gemini-2.5-flash` + Google Search grounding), Web Crypto API (`SHA-256`), and `localStorage`
- **Hosting**: Cloudflare Pages ([https://wouldreadthat.pages.dev](https://wouldreadthat.pages.dev))

---

## Run Locally

No build step or package manager is required.

1. Clone the repository:
   ```bash
   git clone https://github.com/belikemustafa/WouldReadThat.git
   cd WouldReadThat
   ```
2. Open `index.html` directly in your browser, or serve the folder over HTTP:
   ```bash
   python -m http.server 8080
   ```
   Then visit `http://localhost:8080`.