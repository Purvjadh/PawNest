# 🐾 PawNest — Smart Pet Care Platform

<div align="center">

![PawNest Banner](https://img.shields.io/badge/PawNest-Smart%20Pet%20Care-C4532A?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHRleHQgeT0iMjAiIGZvbnQtc2l6ZT0iMjAiPvCfkL48L3RleHQ+PC9zdmc+)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-2D5016?style=for-the-badge)

**India's #1 Smart Pet Care Platform** — a fully responsive, single-page e-commerce experience built with vanilla HTML, CSS & JavaScript.

[🌐 Live Demo](#) · [🐛 Report Bug](#) · [✨ Request Feature](#)

</div>

---

## 📸 Preview

```
┌────────────────────────────────────────────────┐
│  🐾 PawNest          Services  Shop  Plans  ⭐  │  ← Fixed Nav
├───────────────────────┬────────────────────────┤
│                       │                        │
│  Your Pet Deserves    │      🐕                │  ← Hero
│  The Very Best Care   │   [floating cards]     │
│                       │                        │
├───────────────────────┴────────────────────────┤
│  ✂️ Grooming  🏥 Vet  🥣 Food  🎾 Toys  🏠 ...  │  ← Services
├────────────────────────────────────────────────┤
│         Why PawNest? — Built for Pets.         │  ← Why Us (dark)
├────────────────────────────────────────────────┤
│  🛒 Shop  [All | Food | Toys | Grooming | ...]  │  ← Product Grid
├────────────────────────────────────────────────┤
│     🌱 Basic   🌟 Pro (featured)   👑 Elite     │  ← Care Plans
├────────────────────────────────────────────────┤
│              ⭐ Pet Parents Love Us             │  ← Reviews
└────────────────────────────────────────────────┘
```

---

## ✨ Features

### 🛍️ E-Commerce Core
- **Product Catalogue** — 12 products across 4 categories (Food, Toys, Grooming, Accessories)
- **Filter Tabs** — Instantly filter products by category with smooth re-renders
- **Add to Cart** — One-click add with live "In Cart" button state feedback
- **Cart Drawer** — Slide-in cart panel with quantity controls and item removal
- **Checkout Flow** — Order confirmation modal with a generated Order ID
- **Cart Badge** — Live item count in the nav bar

### 🎨 Design & UX
- **Warm earthy palette** — cream, amber, rust, forest green & deep brown
- **Fraunces + DM Sans** — editorial serif paired with a clean humanist sans-serif
- **Floating cards** in the hero section with a gentle float animation
- **Hover micro-interactions** — card lifts, gradient underlines, button transitions
- **Toast notifications** — non-intrusive "item added" feedback
- **Fully responsive** — works beautifully on mobile, tablet and desktop

### 🏗️ Sections
| Section | Description |
|---|---|
| **Hero** | Bold headline, CTAs, key stats, animated pet illustration |
| **Services** | 6 service cards — Grooming, Vet, Food, Toys, Boarding, Accessories |
| **Why PawNest** | Dark feature section with stat tiles |
| **Shop** | Filterable product grid with add-to-cart functionality |
| **Care Plans** | 3-tier pricing — Basic / Pro / Elite |
| **Reviews** | 3 customer testimonials |
| **Footer** | Brand info and site links |

---

## 🚀 Getting Started

No build tools. No dependencies. No npm install. Just open and go.

```bash
# Clone the repo
git clone https://github.com/your-username/pawnest.git

# Navigate into it
cd pawnest

# Open in your browser
open index.html
```

Or simply drag `index.html` into any browser window.

---

## 📁 Project Structure

```
pawnest/
└── index.html          # Everything — HTML, CSS & JS in one file
```

This is an intentionally single-file project — perfect for rapid prototyping, demos, and portfolio pieces. No framework overhead, no bundler configuration.

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Markup | Semantic HTML5 |
| Styling | Vanilla CSS3 (CSS Variables, Grid, Flexbox, Animations) |
| Logic | Vanilla JavaScript (ES5-compatible) |
| Fonts | Google Fonts — [Fraunces](https://fonts.google.com/specimen/Fraunces) + [DM Sans](https://fonts.google.com/specimen/DM+Sans) |
| Icons | Unicode Emoji |

**Zero external JS dependencies.**

---

## 🎨 Design System

### Colour Palette

| Token | Hex | Usage |
|---|---|---|
| `--cream` | `#FDF6EC` | Page background |
| `--warm` | `#F5E6CC` | Card backgrounds, borders |
| `--amber` | `#E8A830` | Accents, stars, badges |
| `--rust` | `#C4532A` | Primary CTA, prices |
| `--forest` | `#2D5016` | Secondary actions |
| `--sage` | `#6B8F4E` | Category labels, tags |
| `--brown` | `#3E2009` | Headings, hero dark bg |
| `--muted` | `#7A6652` | Body text, descriptions |

### Typography

```css
/* Display / Headings */
font-family: 'Fraunces', serif;   /* Optical sizing, italic styles */

/* Body / UI */
font-family: 'DM Sans', sans-serif;  /* Clean, legible at small sizes */
```

---

## 🛒 Cart & State Management

State is managed entirely in plain JavaScript — no libraries required.

```js
// Cart shape
var cart = {
  1: { id: 1, name: "Royal Canin Adult Dog Food", emoji: "🥩", price: 1299, qty: 2 },
  3: { id: 3, name: "Bounce & Fetch Ball Set",    emoji: "🎾", price: 349,  qty: 1 },
};
```

Key functions:

| Function | Purpose |
|---|---|
| `renderProducts()` | Renders the product grid (respects active filter + cart state) |
| `updateCartUI()` | Syncs cart count badge, totals, drawer contents |
| `onAddToCart(e)` | Adds/increments item, shows toast, opens drawer |
| `onCartAction(e)` | Handles inc / dec / remove actions inside cart |
| `openCart() / closeCart()` | Toggles the slide-in cart drawer |

---

## 🧩 Product Data

Add or edit products by modifying the `PRODUCTS` array at the top of the `<script>` block:

```js
var PRODUCTS = [
  {
    id:    1,
    name:  "Royal Canin Adult Dog Food",
    cat:   "food",          // food | toys | grooming | accessories
    emoji: "🥩",
    price: 1299,            // in INR
    desc:  "Complete nutrition for adult dogs..."
  },
  // ... add more here
];
```

---

## 📱 Responsive Breakpoints

| Breakpoint | Layout Changes |
|---|---|
| `> 900px` | Full 2-column hero, side-by-side sections, 3-column reviews |
| `≤ 900px` | Single-column hero, stacked sections, single-column reviews, nav links hidden |
| `≤ 600px` | Reduced section padding |

---

## 🗺️ Roadmap

- [ ] Persistent cart via `localStorage`
- [ ] Product detail modal / lightbox
- [ ] Search bar with live filtering
- [ ] Wishlist functionality
- [ ] Backend integration (Node.js / Firebase)
- [ ] Payment gateway (Razorpay / Stripe)
- [ ] User accounts & order history
- [ ] Admin dashboard for inventory management

---

## 🤝 Contributing

Contributions are welcome!

```bash
# Fork the repo, then:
git checkout -b feature/your-feature-name
git commit -m "feat: add your feature"
git push origin feature/your-feature-name
# Open a Pull Request
```

Please keep PRs focused — one feature or fix per PR.

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.

---

<div align="center">

Made with ❤️ for pets across India 🇮🇳

**🐾 PawNest** — *Because every pet deserves the very best.*

</div>