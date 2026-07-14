# MiniShop — Mini E-Commerce

A modern, responsive fashion e-commerce storefront built with vanilla HTML, CSS, and JavaScript. No build step required — open and run anywhere.

![MiniShop Preview](https://images.unsplash.com/photo-1441984904996-e0b87a68711a?w=1200&h=400&fit=crop)

## Features

- **Product catalog** — Dynamic grid with 9 products loaded from JavaScript
- **Category filters** — All, Sales, New, Hot, Trends
- **Shopping cart** — Add/remove items, quantity controls, persistent via `localStorage`
- **Wishlist** — Save favorites with heart toggle
- **Product search** — Live search overlay with quick-add
- **Dark / light theme** — Toggle with system preference detection
- **Newsletter subscribe** — Email validation with toast feedback
- **Mobile responsive** — Hamburger menu, touch-friendly layout
- **Accessibility** — Semantic HTML, ARIA labels, keyboard (Escape to close modals)

## Quick Start

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/mini-e-commerce.git
   cd mini-e-commerce
   ```

2. Open in a browser:
   - Double-click `index.html`, or
   - Use a local server (recommended):
     ```bash
     npx serve .
     ```
     Then visit `http://localhost:3000`

No npm install or build process is required.

## Project Structure

```
mini-e-commerce/
├── index.html      # Main page
├── style.css       # Styles + CSS variables (themes)
├── app.js          # Cart, wishlist, search, theme logic
├── README.md       # This file
├── LICENSE         # MIT License
└── .gitignore
```



## Browser Support

Chrome, Firefox, Safari, Edge (latest versions). Uses `localStorage` for cart and theme persistence.

## License

MIT — see [LICENSE](LICENSE) for details.

## Author

Designed by **A. Patrick**
