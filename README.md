# Nova — Responsive Landing Page

**Nova** is a modern, premium, and fully responsive single-page agency/landing page designed with clean typography, dynamic scroll animations, and interactive vanilla JavaScript features. Built strictly with semantic HTML5, custom-property-driven CSS3, and modern ES6+ JavaScript — lightweight, fast, and highly customizable.

---

## 🚀 Live Demo & Preview

To run the project locally, simply open `index.html` in any modern web browser or launch it using a local development server (such as VS Code's Live Server extension).

---

## ✨ Features

- **📱 Fully Responsive Design** — Handcrafted media queries ensure a flawless layout across smartphones, tablets, laptops, and ultra-wide desktop monitors.
- **⚡ Intersection Observer Animations**
  - **Scroll-Reveal:** Elements fade and slide smoothly into view as the user scrolls.
  - **Animated Stat Counters:** Numeric indicators in the Hero section increment dynamically when visible.
- **🔗 Interactive Navigation**
  - **Dynamic Navbar:** Changes opacity, height, and background color upon scrolling past 40px.
  - **Active Link Highlighting:** Detects the current viewport section and highlights the corresponding navbar link in real time.
  - **Mobile Hamburger Menu:** Fully animated navigation drawer for compact displays that auto-closes upon navigation click.
- **💰 Tiered Pricing Section** — Clean, multi-tiered service options with subtle hover states and badge callouts.
- **📨 Interactive Contact Form** — Real-time form submission validation and user-friendly success messaging (front-end demo).
- **🔝 Smart "Back to Top" Button** — Appears dynamically after scrolling 400px, providing a smooth animated scroll back to the top.

---

## 🛠️ Technology Stack

| Layer         | Technology                                                                 |
|---------------|----------------------------------------------------------------------------|
| **Markup**    | Semantic HTML5 (`header`, `nav`, `section`, `footer`, `form`)              |
| **Styling**   | Custom CSS3 with CSS Variables for theming                                 |
| **Fonts**     | [Poppins](https://fonts.google.com/specimen/Poppins) via Google Fonts (300–800) |
| **Interactions** | Vanilla ES6+ JavaScript (Intersection Observer, `requestAnimationFrame`) |

---

## 📁 Project Structure

```
responsive-landing-page/
├── index.html    # Semantic HTML layout with all page sections
├── style.css     # Responsive styling, CSS variables, animations & utilities
├── script.js     # Navbar scroll, scroll-reveal, counters & form handling
└── README.md     # Project documentation
```

---

## 🎨 Sections

| Section       | Description                                                       |
|---------------|-------------------------------------------------------------------|
| **Hero**      | Headline, tagline, dual CTA buttons, animated stat counters       |
| **Features**  | Six feature cards in a responsive grid with emoji icons            |
| **About**     | Company overview with checklist highlights                        |
| **Services**  | Three service offering cards (Design, Development, SEO)           |
| **Pricing**   | Three-tier pricing plans (Starter / Professional / Enterprise)    |
| **Contact**   | Name, email & message form with success feedback                  |
| **Footer**    | Quick links, social links, copyright                              |

---

## ⚙️ Customization

### Color Palette

All colors are controlled via CSS custom properties in `style.css`. Update the `:root` block to re-theme the entire site instantly:

```css
:root {
  --primary: #6c5ce7;       /* Main brand color (violet) */
  --primary-dark: #4834d4;  /* Hover/active state */
  --accent: #00cec9;        /* Accent color (turquoise) */
  --dark: #12141d;          /* Dark text & backgrounds */
  --text-light: #6b7280;    /* Muted text */
  --bg-light: #f8f9fc;      /* Light section backgrounds */
}
```

### Stat Counters

Modify the `data-count` attribute in `index.html` to change target values:

```html
<h3 data-count="200">0</h3>
```

---

## 💻 Getting Started

1. **Clone or download** this repository.
2. **Open directly:** Double-click `index.html` to view in your default browser.
3. **Dev server (recommended):**
   ```bash
   # Using VS Code Live Server extension, or:
   npx serve .
   ```

---

## 📝 License

This project is open-source and available for educational and personal portfolio purposes.
