<p align="right" dir="ltr">
  <a href="./README.md" lang="fr" hreflang="fr" rel="alternate" title="Lire la doc en français" aria-label="Lire la doc en français">Français</a> · 🇬🇧 <strong>English</strong>
</p>

# Frontend Mentor – Testimonials grid section (solution)

[![Vite](https://img.shields.io/badge/Vite-⚡-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/) [![Tailwind CSS v4](https://img.shields.io/badge/Tailwind%20CSS-v4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/) [![Netlify](https://img.shields.io/badge/Netlify-deploy-00C7B7?logo=netlify&logoColor=white)](https://www.netlify.com/) [![Live](https://img.shields.io/badge/Live-jb--fem--testimonials--grid--section.netlify.app-brightgreen)](https://jb-fem-testimonials-grid-section.netlify.app/)

This repo contains my solution to **[Testimonials grid section](https://www.frontendmentor.io/challenges/testimonials-grid-section-Nnw6J7Un7)** by Frontend Mentor.

> 🎯 Personal goal: master CSS Grid and Tailwind v4 pseudo‑element utilities.

---

## 🔎 Overview

### The challenge

Recreate the testimonials section according to the design while ensuring:

- **semantic** and **accessible** HTML;
- a **responsive** grid faithful to the desktop layout (4‑column choice);
- clean, maintainable code with **Tailwind v4**.

### Screenshot

![Solution screenshot](https://jb-fem-testimonials-grid-section.netlify.app/og.jpg)

### Links

- Live: https://jb-fem-testimonials-grid-section.netlify.app/

---

## 🚀 Running the project

```bash
npm install
npm run dev      # local server
npm run build    # production build (dist/)
npm run preview  # preview the build locally
```

---

## 🧱 Built with

- **Semantic HTML5** (`main`, `ul/li`, `figure/figcaption/img` for testimonials)
- **Tailwind CSS v4** (CSS‑first approach; tokens via `@theme`)
- **Mobile‑first** workflow
- **Local WOFF2 fonts** (Barlow Semi Condensed 500/600) + `font-display: swap`
- **Vite** (fast build, console/debugger stripped, fingerprinted assets)
- **Netlify** (security headers & caching via `netlify.toml`)

## 🧭 Approach & implementation choices

### HTML structure

### 1) Semantic structure

The whole component is a **group of attributed quotations**. The semantic model I chose:

- a **landmark** `<section>` with a unique heading, referenced by `aria-labelledby`;
- a **list** `<ul>` of `<li>` items to represent the collection of testimonials;
- each item is an **autonomous figure** (`<figure>`) grouping:
  - the **attribution** in `<figcaption>` (avatar, name, status);
  - the **quotation** in `<blockquote>` (headline/catchphrase + body text).

This clearly expresses “a set of testimonials, each being a quotation with its author”, which **helps screen readers**, improves **structural navigation**, and remains **portable** (each figure can live elsewhere in the document if needed).

#### Simplified structure

```html
<section aria-labelledby="testimonials-heading">
  <h1 id="testimonials-heading" class="sr-only"></h1>
  <ul>
    <li>
      <figure>
        <figcaption>
          <img />
          <div>
            <h2></h2>
            <p></p>
          </div>
        </figcaption>
        <blockquote>
          <p></p>
          <p></p>
        </blockquote>
      </figure>
    </li>
    <!-- ... -->
  </ul>
</section>
```

**Semantic rationale**

- `<blockquote>` conveys the **quotation** semantics;
- `<figcaption>` **attributes** the quote to its author and binds avatar + name structurally;
- `<ul>` announces “multiple testimonials” (list navigation in AT);
- `aria-labelledby` binds the section heading to its content.

> ℹ`figure` is not limited to images: it’s a semantic container for **self‑contained content** (photo, table, code, quote, etc.) accompanied by a **caption/attribution** via `<figcaption>`. Here, it strengthens the _quote + attribution_ relationship without bloating the heading hierarchy.

### 2) Responsive grid (Tailwind v4)

The desktop layout requires **4 columns** with cards spanning multiple columns/rows. The grid is mobile‑first (1 column in DOM order), then uses **explicit placement** at the `xl` breakpoint.

```html
<ul
  class="grid grid-cols-1 gap-8 md:grid-cols-2 md:grid-rows-[auto_auto] xl:auto-rows-fr xl:grid-cols-4"
>
  <!-- Daniel (wide, spans 2 columns) -->
  <li class="xl:col-span-2">...</li>

  <!-- Jonathan (top, col 3) -->
  <li class="xl:col-start-3">...</li>

  <!-- Jeanette (bottom, col 1) -->
  <li class="xl:col-start-1 xl:row-start-2">...</li>

  <!-- Patrick (wide bottom card, spans 2 cols, starts at col 2) -->
  <li class="xl:col-span-2 xl:col-start-2 xl:row-start-2">...</li>

  <!-- Kira (tall right card, spans 2 rows) -->
  <li class="xl:col-start-4 xl:row-span-2">...</li>
</ul>
```

**Practical notes**

- `xl:auto-rows-fr` gives uniform row heights; combined with `h-full` on each `figure`, cards fill their grid cell.
- Keep the **logical DOM order** (important for assistive tech) and apply `col-start/row-span` only on desktop.

---

## ♿ Accessibility (A11y)

- **Semantic group** of testimonials: real `<ul>` of `<li>` items (list navigation in screen readers).
- **Attributed quote**: `<blockquote>` + `<figcaption>` inside an autonomous `<figure>`.
- **DOM order = visual order** (important in responsive grids).

## ⚡ Performance

- **Tailwind v4 JIT** → minimal CSS output.
- **WOFF2 fonts** + targeted `preload` + `swap`.
- **Vite**: `sourcemap: false`, `drop: ["console","debugger"]`, `assetsInlineLimit: 0` to avoid asset inlining.
- **Netlify**: long‑term cache for fingerprinted assets/fonts; security headers for the production preview.

---

## 🧪 My process

### Technologies used

- **Semantic HTML5 markup**
- **CSS custom properties** (via Tailwind v4 tokens in @theme)
- **Mobile‑first workflow**
- **Vite** (bundler/build)
- **Tailwind CSS v4**
- **Netlify** (hosting & headers)
-

### What I learned

- A **`<figure>` isn’t just for images**: it’s a semantic container for **self‑contained content** paired with a **caption/attribution** via `<figcaption>`. For testimonials, grouping **`<blockquote>` + attribution** inside `figure` strengthens the logical relationship and improves accessibility.
- Modeling a **testimonials group** as a real **list** (`<ul>` → `<li>`) makes navigation and understanding easier for assistive technologies.
- A **grid** layout with **explicit placement** (`col-span`, `col-start`, `row-span`) reads well with Tailwind v4 and stays faithful to mobile‑first principles.

### Useful resources

- Tailwind v4 – `@theme` & tokens: https://tailwindcss.com/docs/theme
- MDN – [`<figure>` & `<figcaption>`](https://developer.mozilla.org/docs/Web/HTML/Element/figure)
- MDN – [`<blockquote>`](https://developer.mozilla.org/docs/Web/HTML/Element/blockquote)
- Tailwind v4 – [Grid columns / rows / placement](https://tailwindcss.com/docs/grid-column)

## 👤 Author

- Website (preview) — https://www.julienborgeon.fr

---

## 🙌 Acknowledgments

Thanks to **Frontend Mentor** for the design and the community for feedback.
Shout‑out to MDN & Tailwind for their excellent documentation.

---

## 📁 Project structure

```bash
└── 📁testimonials-grid-section
    └── 📁.vscode
        ├── settings.json
    └── 📁public
        └── 📁assets
            ├── bg-pattern-quotation.svg
            ├── favicon-32x32.png
            ├── image-daniel.jpg
            ├── image-jeanette.jpg
            ├── image-jonathan.jpg
            ├── image-kira.jpg
            ├── image-patrick.jpg
        └── 📁fonts
            ├── barlow-semi-condensed-v15-latin-500.woff2
            ├── barlow-semi-condensed-v15-latin-600.woff2
    └── 📁src
        ├── main.css
    ├── .gitattributes
    ├── .gitignore
    ├── .prettierrc
    ├── index.html
    ├── netlify.toml
    ├── package-lock.json
    ├── package.json
    ├── README.en.md
    ├── README.md
    └── vite.config.js
```
