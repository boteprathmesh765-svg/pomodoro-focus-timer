# Pomodoro Focus Timer — Documentation

A clean, distraction-free, single-file Pomodoro Focus Timer web application built with vanilla HTML, CSS, and JavaScript in [`index.html`](./index.html), with zero external libraries, CDNs, or frameworks.

---

## 1. Overview

The Pomodoro Focus Timer helps structure work sessions and short breaks in a calm, responsive interface that works seamlessly on both desktop and mobile screens.

- **File:** `index.html` (single self-contained file)
- **Dependencies:** None (pure HTML5, CSS3, and ES5/ES6 JavaScript)
- **Audio:** Synthesized in-browser using the Web Audio API (no external audio files)

---

## 2. Features

- **Two Timer Modes:**
  - **Work (`25:00`):** Focused work session with a warm terracotta accent (`#d95d39`).
  - **Short Break (`05:00`):** Rest session with a calm sage-teal accent (`#2a7f62`).
- **Timer Controls:**
  - **Start:** Begins or resumes the countdown and initializes the Web Audio context.
  - **Pause:** Freezes the remaining time and allows resuming later.
  - **Reset:** Stops the timer and restores the full duration of the selected mode.
- **Live Countdown & Progress Ring:**
  - Displays time in `MM:SS` format using `tabular-nums` so digits do not shift horizontally.
  - Animates an inline SVG circular progress ring around the countdown.
- **Dynamic Browser Tab Title:**
  - Updates `document.title` live during active or paused sessions (e.g., `24:59 — Work | Pomodoro`) and resets to `Pomodoro Focus Timer` when reset.
- **Completion Chime (Web Audio API):**
  - Plays a soft two-tone sine-wave chime (`587.33 Hz` → `880.00 Hz`) with a smooth exponential gain fade-out when the timer hits `00:00`.
- **Responsive & Accessible Design:**
  - Centered flexbox layout (`min-height: 100dvh`) with `overflow-x: hidden` to guarantee zero horizontal scrolling on desktop and mobile devices.
  - Accessible `aria-pressed` mode toggles, `aria-live="polite"` status updates, and keyboard focus outlines.
  - Inline SVG data-URI favicon to prevent `/favicon.ico` 404 errors.

---

## 3. How to Use

1. **Open directly in a browser:**
   Double-click `index.html` or open it in any modern web browser.
2. **Or serve locally:**
   ```bash
   python3 -m http.server 8000
   ```
   Then visit `http://localhost:8000/index.html`.
3. Select **Work · 25m** or **Break · 5m**, then click **Start**.

---

## 4. Technical Architecture

| Component | Details |
| :--- | :--- |
| **Markup** | Semantic `<main>`, `<section>`, `<header>`, inline `<svg>` progress ring, and accessible `<button>` controls with unique IDs (`#mode-work`, `#mode-break`, `#btn-start`, `#btn-pause`, `#btn-reset`). |
| **Styling** | CSS custom properties (`--bg`, `--surface`, `--accent`, etc.) switched via `body[data-mode="break"]`, system font stack, and responsive media query for screens `<= 380px`. |
| **Timing Engine** | Drift-free countdown using `endTimestamp = Date.now() + remainingMs` evaluated every `250ms` so background tab throttling does not cause time drift. |
| **Audio Engine** | Lazy `AudioContext` initialization on user gesture (**Start** click) to comply with browser autoplay policies, generating two soft sine-wave notes on completion. |

---

## 5. Verification Summary

- **Desktop (`1280×800`) & Mobile (`375×812`):** Verified centered card layout, zero horizontal overflow, clean button spacing, live countdown, Pause/Reset behavior, mode switching, and live `<title>` updates.
- **Console:** Zero JavaScript errors and zero resource/network errors.
