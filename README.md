# 🍽 Tapy Food — Premium Food Delivery Website

> **Fresh Meals, Delivered Fast.**
> A production-ready, single-page food delivery website built with pure HTML & CSS — no frameworks, no JavaScript libraries, just clean craftsmanship.

---

## 📸 At a Glance

| Feature | Details |
|---------|---------|
| 🏷 **Project Name** | Tapy Food |
| 🎨 **Design Theme** | Starbucks-Inspired (Green on Warm Cream) |
| 🔤 **Font** | [Inter](https://fonts.google.com/specimen/Inter) via Google Fonts |
| 🖼 **Images** | Real photography from [Unsplash](https://unsplash.com) |
| 📱 **Responsive** | ✅ Mobile, Tablet & Desktop |
| ⚙️ **Tech Stack** | HTML5 + CSS3 (Vanilla — no frameworks) |

---

## 🎨 Design Language

### Philosophy

This project follows a **flat, single-accent design system** inspired by Starbucks' visual identity:

- ✅ **Do** use the tertiary green (`#006241`) as the sole interactive accent
- ✅ **Do** let the warm cream canvas breathe — white space is a feature
- ✅ **Do** use full-pill buttons (`border-radius: 100px`) for all CTAs
- ❌ **Don't** introduce gradients — the system is flat on purpose
- ❌ **Don't** mix in alternate accent colors — the single-accent rule is load-bearing

### 🎨 Color Palette

| Swatch | Token | Hex | Usage |
|--------|-------|-----|-------|
| 🟢 | **Primary** | `#1E3932` | Headlines, core text, footer background |
| 🫒 | **Secondary** | `#6F7E72` | Captions, metadata, borders |
| 🌿 | **Tertiary** | `#006241` | Buttons, links, badges — the sole interactive accent |
| 🍶 | **Neutral** | `#F2F0EB` | Page background, subtle fills |
| 🧈 | **Surface** | `#FBF8F0` | Cards, alternate section backgrounds |
| ☁️ | **On-Primary** | `#FBF8F0` | Text on dark/tertiary backgrounds |

### 🔤 Typography Scale

All text uses the **Inter** typeface loaded from Google Fonts.

| Level | Size | Weight | Use Case |
|-------|------|--------|----------|
| **Display** | `4.5rem` | 700 | Hero headline |
| **H1** | `2.3rem` | 600 | Page-level headings |
| **H2** | `1.75rem` | 600 | Section titles |
| **H3** | `1.25rem` | 600 | Card titles |
| **Body** | `1rem` | 400 | Paragraphs, descriptions |
| **Label** | `0.78rem` | 600 | Tags, badges, form labels (uppercase) |

### 🟢 Component Tokens

| Component | Style |
|-----------|-------|
| **Button (Primary)** | `bg: #006241` · `text: #FBF8F0` · `radius: 100px` · `padding: 14px 28px` |
| **Button (Secondary)** | `bg: transparent` · `border: 1.5px` · `radius: 100px` |
| **Cards** | `bg: #FBF8F0` · `radius: 20px` · `shadow: subtle` · hover lift |
| **Table** | `header-bg: #1E3932` · `radius: 20px` · zebra-free, hover-tinted rows |
| **Inputs** | `bg: #FFFFFF` · `border: 1.5px` · `radius: 14px` · green focus ring |
| **Navbar** | Glassmorphic · `backdrop-filter: blur(16px)` · sticky top |

---

## 🏗 Project Structure

```
Cssselectors/
├── 📄 index.html      ← Full single-page website (semantic HTML5)
├── 🎨 styles.css       ← Complete design system + all component styles
└── 📘 README.md        ← You are here!
```

### No External Dependencies 🎉

- **Zero JavaScript** — all interactions are CSS-only (hover effects, transitions, mobile nav toggle via inline onclick)
- **Zero CSS frameworks** — every rule is hand-authored
- **Google Fonts** — loaded via `<link>` tag (Inter, 4 weights)
- **Unsplash** — images hotlinked from Unsplash CDN (high-quality, royalty-free)

---

## 📑 Page Sections

Here's what the page contains, top to bottom:

| # | Section | Description |
|---|---------|-------------|
| 1 | 🧭 **Navbar** | Sticky glassmorphic nav with logo, links, and a green "Order Now" CTA pill |
| 2 | 🦸 **Hero** | Split layout — headline + stats on left, food image with floating badge on right |
| 3 | ✨ **Features** | 6-card grid showcasing why users should choose Tapy Food |
| 4 | 📖 **Our Story** | Two-column split — restaurant image + mission text with a checklist |
| 5 | 🍕 **Best Restaurants** | 4 restaurant cards with real food photos, cuisine tags, ratings & delivery info |
| 6 | 🔥 **Best Sellers** | 4 food item cards with pricing badges, descriptions, and "Add to Cart" buttons |
| 7 | 📊 **Top Restaurants** | Styled data table — Top 10 leaderboard with rank badges and city tags |
| 8 | 📣 **CTA Banner** | Full-width tertiary green banner prompting users to start ordering |
| 9 | 📬 **Contact** | Split layout — contact methods on left, styled form card on right |
| 10 | 🦶 **Footer** | 4-column grid (brand + 3 link columns), social icons, legal links |

---

## 🖼 Image Sources

All images are high-quality photographs sourced from **Unsplash** and hotlinked via their CDN:

| Image | Photographer Credit (Unsplash) | Used In |
|-------|-------------------------------|---------|
| Gourmet food spread | Unsplash Community | Hero section |
| Restaurant interior | Unsplash Community | Our Story |
| North Indian cuisine | Unsplash Community | Restaurant Card — The Royal Kitchen |
| Wood-fired pizza | Unsplash Community | Restaurant Card — Pizza Paradise |
| Sushi platter | Unsplash Community | Restaurant Card — Sushi Zen |
| South Indian dosa | Unsplash Community | Restaurant Card — Spice Route |
| Margherita pizza | Unsplash Community | Food Card — Margherita Pizza |
| Chicken biryani | Unsplash Community | Food Card — Biryani |
| Paneer butter masala | Unsplash Community | Food Card — Paneer Masala |
| Chocolate brownie | Unsplash Community | Food Card — Brownie Sundae |

> 💡 **Note:** Social media icons (LinkedIn, Twitter, YouTube, Instagram) are sourced from [Flaticon](https://www.flaticon.com).

---

## 🚀 How to Run

It's just HTML & CSS — no build step, no install, no server required!

### Option 1: Double-Click 🖱
```
1. Navigate to the Cssselectors/ folder
2. Double-click index.html
3. It opens in your default browser ✅
```

### Option 2: VS Code Live Server ⚡
```
1. Open the folder in VS Code
2. Install the "Live Server" extension (if not already)
3. Right-click index.html → "Open with Live Server"
4. Hot-reload enabled at http://localhost:5500 ✅
```

### Option 3: Python Quick Server 🐍
```bash
cd Cssselectors
python -m http.server 8080
# Open http://localhost:8080 in your browser ✅
```

---

## 📐 Responsive Breakpoints

The layout adapts seamlessly across devices:

| Breakpoint | Behavior |
|------------|----------|
| `> 1024px` | Full desktop layout — multi-column grids, side-by-side hero |
| `768px – 1024px` | Tablet — 2-column grids, stacked hero |
| `480px – 768px` | Mobile — single-column, hamburger nav, stacked everything |
| `< 480px` | Small mobile — compact stats, full-width buttons |

---

## 🧩 CSS Architecture

The stylesheet is organized into clearly separated sections:

```
styles.css
│
├── 🎛 CSS Custom Properties    → All design tokens (colors, fonts, spacing, shadows)
├── 🔄 Reset & Base             → Box-sizing, smooth scroll, body defaults
├── 🔤 Typography               → Display, h1-h3, body, label styles
├── 📦 Layout Utilities         → .container, .section-padding
├── 🧭 Header / Navigation     → Glassmorphic sticky nav, mobile toggle
├── 🦸 Hero Section             → Grid layout, stats bar, floating badge, animation
├── 🟢 Buttons                  → Primary, secondary, CTA, icon, size variants
├── ✨ About / Features         → Feature grid, split layout, checklist
├── 🍕 Restaurant Cards         → Image overlay badges, meta tags, footers
├── 🔥 Food Cards               → Price badges, truncated descriptions, details
├── 📊 Rankings Table           → Styled table, rank badges, rating cells, city tags
├── 📬 Contact                  → Split layout, form card, input focus states
├── 📣 CTA Banner               → Full-width accent section
├── 🦶 Footer                   → Multi-column grid, social links, bottom bar
└── 📱 Responsive               → Media queries for 1024px, 768px, 480px
```

---

## 🎯 Design Decisions & Rationale

| Decision | Why |
|----------|-----|
| **Single accent color** | Creates a clear visual hierarchy — the eye is drawn to only what matters (CTAs) |
| **Full-pill buttons** | Feels friendly, modern, and distinctive — a Starbucks signature |
| **Flat design (no gradients)** | Keeps the interface clean and lets content + imagery take center stage |
| **Glassmorphic navbar** | Adds depth without breaking the flat aesthetic — subtle, premium feel |
| **CSS-only animations** | Float animation on hero badge + hover transforms — lightweight, no JS needed |
| **Real photos over illustrations** | Food photography triggers appetite and builds trust — critical for a delivery app |
| **Warm cream canvas** | Feels inviting and approachable vs. cold white — aligns with Starbucks warmth |

---

## 📝 License

This is a learning/demo project. Images are © their respective Unsplash photographers and used under the [Unsplash License](https://unsplash.com/license). Social icons from Flaticon under their [free license](https://www.flaticon.com/licensing).

---

<div align="center">

**Built with ❤️ and pure CSS**

🍽 *Tapy Food — Because great food deserves a great experience.*

</div>
