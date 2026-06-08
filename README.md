# Inspirations — An Elegant Editorial Image Gallery

An elegant, interactive, and fully responsive masonry image gallery designed with a premium, dark editorial aesthetic. This project showcases high-quality photography from Unsplash paired with motivational and poetic quotes, tied together by fluid transitions and minimalist design tokens.

---

## ✨ Features

* **Premium Editorial Aesthetic:** Utilizes a carefully curated dark color palette (`#0d0d0d` and gold accents) combined with elegant typography (*Cormorant Garamond* and *Jost*).
* **Pure CSS Masonry Grid:** Implements a multi-column fluid layout (`column-count`) that adapts effortlessly to ultra-wide monitors down to small mobile screens without requiring heavy JavaScript.
* **Staggered Entrance Animations:** Cards gently glide and fade onto the viewport sequentially when the page loads via dynamic JavaScript animation delays.
* **Dynamic Category Filtering:** Instantly filter images across 4 custom categories (*Flora*, *Fauna*, *Landscape*, *Sky & Light*) with an automated asset-counter update.
* **Immersive Lightbox Viewer:** A full-screen interactive modal equipped with responsive navigation arrows, a current index counter, dynamic quote rendering, background scroll locking, and smooth scaling transitions.
* **Keyboard Accessibility:** Supports seamless desktop navigation within the lightbox view (`ArrowRight` for next, `ArrowLeft` for previous, and `Escape` to close).
* **Performance Optimized:** Features native browser-level lazy loading (`loading="lazy"`) and utilizes external image source assets directly from the Unsplash API to maintain a lightweight repository size.

---

## 🛠️ Technologies Used

* **HTML5:** Semantic structure (`<header>`, `<main>`, `<nav>`, `<article>`, `<footer>`).
* **CSS3:** Custom properties (design tokens), `clamp()` for fluid typography, custom SVG background noise, keyframe animations, and modern flexbox/column layouts.
* **JavaScript (ES6+):** Pure, vanilla JavaScript for modal state tracking, dynamic animation styling, filter arrays, keyboard event listeners, and scroll tracking.

---

## 📂 File Architecture

The entire production code is self-contained within a clean, single-file architecture to ensure optimal loading speeds and zero broken asset paths:
```text
image-gallery/
└── index.html        # Contains all semantic layout, custom styling, and script logic
