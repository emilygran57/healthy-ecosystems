# Healthy Ecosystems

Healthy Ecosystems helps people see how everyday food choices affect the
**environment**, the **local economy** and **community health**. Pick a product
and a store to get its **HE Score**, build a shopping list, plan a weekly
budget, see how much of your spending stays local, and compare choices.

**Live site:** https://healthyecosystems.netlify.app

> Product numbers in this demo are sample data. See
> [docs/he-score.md](docs/he-score.md) for how the score works and what still
> needs real data.

## Pages

| Page | File | What it does |
|---|---|---|
| Home | `index.html` | Rotating slogans, impact calculator, how it works, featured products |
| Features | `features.html` | A tour of every demo screen with live previews |
| About | `about.html` | Mission and why it matters |
| Demo dashboard | `demo.html` | Ecosystems Score, emissions, local dollars, health gauge, weekly budget |
| Search | `search.html` | Filter products and add them to your list |
| Product | `product.html?id=apples` | One product's impact by store, plus better swaps |
| Compare | `compare.html` | Two products side by side |
| List | `list.html` | Your shopping list and totals |
| Budget Planner | `budget.html` | Builds a week's basket for a budget, like $100 (opened from the dashboard) |
| Local Dollar | `local.html` | How much spending stays local, and emissions by food group (opened from the dashboard) |
| Profile | `profile.html` | Your scores, top items and leaderboard |
| Scan | `scan.html` | Placeholder for the mobile app's barcode scanner |

## How the code is organized

- `data.js`: sample products and stores, the **HE Score** (`HE_SCORE`,
  `scoreProduct`), the local-dollar model, the budget planner and the
  shopping list, which is saved in the browser.
- `app.js`: page behavior. Each page sets `<body data-page="…">`.
- `style.css`: all styles. The colors and fonts come from the Figma design.
- `assets/`: images and icons.
- `docs/he-score.md`: the scoring method, sample results and open questions.

It's plain HTML, CSS and JavaScript, with no build step or dependencies.

## Run it locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Making changes

1. Create a branch for your change.
2. Open a pull request and ask a teammate to review it.
3. Once it's merged into `main`, the live site updates automatically on Netlify.

When you change `style.css`, `data.js` or `app.js`, bump the `?v=` number on
their `<link>` and `<script>` tags in every page, so browsers load the new
version instead of a saved copy.

## Design

The design comes from the team's Figma file, **App Prototype**
(Hompage prototype page).
