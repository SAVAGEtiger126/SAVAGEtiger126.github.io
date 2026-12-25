# STARK // Archive Table — Offline HUD

A single-file, offline-first worldbuilding and lore archive styled after a holographic glass-table HUD. It runs entirely in the browser with zero backend, zero accounts, and zero external dependencies—just one self-contained HTML file.

## Features

- **Organized Dossier Categories** — Browse, filter, and track entries across 9 built-in categories (`Characters`, `Locations`, `Abilities`, `Tech`, `Factions & Crew`, `Artifacts & Anomalies`, `Events & Flashpoints`, `Media & Bleed Origins`, and `Sensory Anchors`), plus a live telemetry rail showing schema version, custom/N/A counts, duplicate IDs, and sealed records.
- **Full Dossier Editor** — Create, edit, duplicate, or delete records with titles, subtitles, custom IDs, canon/log dates, lucidity states (`Non-Lucid`, `Semi-Lucid`, `Lucid`), aliases, story arcs, tags, summaries, extended notes, and portrait images (via file upload or URL) with selectable hologram tint colors.
- **3-Mode Rating System** — Every primary ranking (`Threat`, `Intrigue`, `Narrative Gravity`, `Strength`, `Intelligence`, `Fidelity`, `Aura`) and secondary filter (`Control Friction`, `Timeline Volatility`, `Clearance Tier`, `Arc Readiness`) supports:
  - **Preset** — Standard numeric (`1–10`), tier, or qualitative scales.
  - **N/A** — Cleanly excluded from rankings and sorted to the bottom.
  - **Other / Custom** — Inline free-text label highlighted in violet.
- **Cross-References & Duplicate Detection** — Link related dossiers together with custom relation labels and jump directly between them. Duplicate record IDs trigger live warnings in the toolbar, telemetry panel, editor, and JSON Inspector without deleting data.
- **Search, Filter & Sort** — Instant full-text search across titles, IDs, dates, aliases, tags, arcs, links, notes, and custom rating text, paired with multi-filter dropdowns and ascending/descending sorting.
- **Local Redacted Lock** — Seal private or spoiler entries behind a local passphrase (default: `stark`, changeable in-app). Locked entries blur their portraits, hide summaries/notes from search and previews, and mask content in the JSON Inspector until unlocked.
- **Live JSON Inspector & Schema Reference** — Toggle the right-hand dock to inspect or directly edit either the selected record or the full archive JSON, format/copy code, view the schema reference, or reset to the built-in sample dataset.
- **Multi-Step Undo & Safe Purge** — Automatically snapshots up to 15 previous states before edits, deletions, imports, JSON overwrites, or a full `Delete All` wipe.
- **Import & Export** — Save backups as `.json`, import existing `.json` archives, or click **Export HTML** to download a brand-new, self-contained HTML file with all of your current data baked directly inside.

## How to Run

### Option 1: GitHub Pages (Recommended for iPhone / Mobile)
1. Upload the app file as `index.html` to a public GitHub repository.
2. Go to **Settings → Pages**, set the branch to `main` (`/ root`), and save.
3. Open the live URL in Safari, then tap **Share → Add to Home Screen** for a full-screen offline-ready app experience with native `localStorage` persistence.

### Option 2: Desktop Browser
- Download `index.html` and double-click it to open locally in Chrome, Firefox, Edge, or Safari.

## Data & Privacy

- **100% Local Storage** — Changes autosave to your browser's `localStorage`. Nothing is sent to a server.
- **Public Code vs. Private Data** — If hosted on a free GitHub Pages repo, the HTML file itself is public, while your edits in `localStorage` remain private on your device. Avoid saving sensitive info or passwords inside an exported HTML file that you upload publicly.
- **Local Lock Note** — The Redacted Clearance lock is a lightweight client-side privacy veil (FNV-hashed passphrase stored in `localStorage`), meant for hiding spoilers/draft notes rather than high-security encryption.

## JSON Schema (`v1.1`)

Each ranking and secondary filter field follows this structure:

```json
{
  "value": "Canon-Locked",
  "mode": "preset",   // "preset" | "na" | "custom"
  "customText": ""
}
