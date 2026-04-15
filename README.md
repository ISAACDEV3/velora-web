# Velora Web

> A modern e-commerce web application focused on performance and user experience.

---

## Overview

Velora is a fully functional front-end e-commerce platform built with vanilla HTML, CSS, and JavaScript. Designed with a dark luxury aesthetic, it simulates a real-world fashion retail experience — from product browsing to checkout.

---

## Features

- **Responsive design** — mobile-first layout that works across all screen sizes
- **Product catalogue** — 8 products across 8 categories with filtering and sorting
- **Product detail pages** — size selector, colour picker, quantity control, related items
- **Shopping cart** — persistent cart using `localStorage`, quantity editing, promo codes
- **Checkout flow** — multi-step form with shipping options and payment fields
- **Order confirmation** — success page with generated order number
- **Smooth UI** — ANSI-style color system, micro-animations, toast notifications

---

## Pages

| Page | File | Description |
|---|---|---|
| Home | `index.html` | Hero, categories, featured products, promo banner |
| Shop | `products.html` | Full product grid with filters and sorting |
| Product | `product.html` | Detail view with gallery, size/colour picker |
| Cart | `cart.html` | Cart items, promo codes, order summary |
| Checkout | `checkout.html` | Shipping info, delivery method, payment form |
| Success | `success.html` | Order confirmation with order number |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Markup | HTML5 |
| Styling | CSS3 (custom properties, flexbox, grid, animations) |
| Logic | Vanilla JavaScript (ES6+) |
| Storage | `localStorage` for cart persistence |
| Fonts | Google Fonts (Cormorant Garamond + DM Sans) |

No frameworks. No dependencies. No build step.

---

## Project Structure

```
velora/
│
├── index.html          Homepage
├── products.html       Product listing
├── product.html        Product detail
├── cart.html           Shopping cart
├── checkout.html       Checkout
├── success.html        Order confirmation
│
├── css/
│   └── style.css       Full design system
│
└── js/
    ├── cart.js         Cart logic + localStorage
    └── products.js     Product data + helpers
```

---

## Running Locally

No server needed — just open in a browser:

```bash
# Clone the repo
git clone https://github.com/ISAACDEV3/velora-web.git
cd velora-web

# Open in browser
open index.html
# or on Windows:
start index.html
```

Or use VS Code Live Server for the best experience.

---

## Demo Promo Codes

Try these on the cart page:

| Code | Discount |
|---|---|
| `VELORA10` | 10% off |
| `SAVE20` | 20% off |
| `WELCOME15` | 15% off |

---

## Design Decisions

- **No purple gradients** — uses a dark charcoal + gold luxury palette instead
- **Cormorant Garamond** — editorial serif chosen for fashion-brand feel
- **CSS custom properties** throughout — easy to re-theme
- **Mobile-first** — breakpoints at 480px, 768px, and 1024px
- **Performance** — zero dependencies, minimal JS, single CSS file

---

*Built to demonstrate real-world front-end web application concepts.*
