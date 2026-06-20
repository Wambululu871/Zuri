# Zuri Restaurant Responsive UI

Production-ready web interface focused on semantic structure and optimized layout fluidities.

---

## Key Features

- **Responsive layout fluidities** — fluid grid and flexible units ensure consistent rendering across viewport widths from 320px to 4K
- **Structured component layout** — semantic HTML architecture with clearly scoped component boundaries, reducing specificity conflicts and layout drift
- **Optimized static rendering** — zero runtime dependencies; all rendering occurs at parse time with no client-side framework overhead
- **Edge delivery compatibility** — static asset structure is optimized for CDN and edge network distribution with minimal TTFB

---

## Tech Stack

| Layer      | Technology          |
|------------|---------------------|
| Markup     | HTML5               |
| Styling    | CSS3                |
| Scripting  | JavaScript (ES6+)   |
| Deployment | Vercel              |

---

## The Process

This project served as a rigorous exercise in performance optimization — the primary constraint was identifying and stripping redundant markup, selector bloat, and render-blocking patterns that accumulate in typical UI builds. Every layout decision was evaluated against load behavior on constrained network speeds, keeping execution lightweight and the critical rendering path short. The result is a scalable interface that degrades gracefully and scales predictably without relying on abstractions to compensate for structural debt.

---

## How to Run

```bash
# Clone the repository
git clone https://github.com/Benwam/zuri-responsive-ui.git

# Navigate into the project directory
cd zuri-responsive-ui

# Open the entry point in your browser
open index.html
```

> On Linux, substitute `open` with `xdg-open`. On Windows, use `start index.html` or open the file directly from your file explorer.
