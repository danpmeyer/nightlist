# Nightlist

A pocket cocktail book: 43 classic recipes, a "My Bar" checklist that shows what you can actually make, and pinned favorites on the home screen.

## Deploy to GitHub Pages

1. Create a new repo (e.g. `nightlist`) and add these four files to the root: `index.html`, `manifest.json`, `icon-180.png`, `icon-512.png` (and `icon-32.png` if you want a favicon).
2. Commit and push.
3. In the repo, go to **Settings → Pages**, set Source to your main branch, root folder. Save.
4. GitHub gives you a URL like `https://yourname.github.io/nightlist/`. Give it a minute to go live.

## Add it to your iPhone home screen

1. Open the GitHub Pages URL in **Safari** (has to be Safari, not Chrome, for this to work).
2. Tap the Share icon → **Add to Home Screen**.
3. It'll launch full-screen with no browser bar, using the glass icon as its app icon.

## How it works

- **Home** shows your pinned favorites, everything you can fully make with what's checked in My Bar, and anything you're just one ingredient away from.
- **Cocktails** is the full searchable, filterable list of all 32 recipes.
- **My Bar** is a checklist of spirits, liqueurs, mixers, and bitters — flip on what's actually on your shelf.
- Tap any drink to see the full recipe: ingredients with amounts, garnish, and numbered steps. Tap the pushpin to favorite it.
- Everything (bar contents + favorites) is saved locally on your phone via localStorage — no account, no server, no tracking.

## Adding more cocktails later

Open `index.html` and find the `COCKTAILS` array near the top of the `<script>` block. Each entry looks like:

```js
{id:"old-fashioned", name:"Old Fashioned", category:"Whiskey", glass:"Rocks",
  ingredients:[["bourbon","2 oz"],["simple-syrup","1/4 oz"],["angostura-bitters","2 dash"]],
  garnish:"Orange peel",
  steps:["Add bourbon, simple syrup, and bitters to a rocks glass with ice.", "..."]}
```

Ingredient keys (like `"bourbon"`) must match an id in the `BAR_ITEMS` list just above it — that's what makes the "My Bar" matching work. If you use a new ingredient, add it to `BAR_ITEMS` first so it shows up as a toggle. Every ingredient used anywhere in `COCKTAILS` should have a matching entry in `BAR_ITEMS`, or that ingredient will never be checkable and the recipe will never show as "ready to pour."

Categories currently in use (each gets its own neon color): `Whiskey`, `Gin`, `Rum`, `Tequila & Mezcal`, `Vodka`, `Brandy & Cognac`, `Sparkling`. Add a new one by adding it to `CATEGORY_COLOR` and `CATEGORY_ORDER`.

Glass shapes are drawn as small SVG icons in `GLASS_SVG` rather than emoji, so they render identically everywhere instead of depending on the device's emoji set. Reuse an existing glass name (`Rocks`, `Coupe`, `Martini`, `Collins`, `Flute`, `Mule Mug`, `Hurricane`, `Wine Glass`) for a new recipe, or add a new key to `GLASS_SVG` with your own path if you need a new glass shape.
