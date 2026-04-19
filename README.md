# Frontend Mentor - Order Summary Component Solution

This is a solution to the [Order Summary Component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/order-summary-component-QlSeEVJfn).

### Screenshot

![Order Summary Component Screenshot](./screenshot.png)

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)

---

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the card on desktop screen sizes
- See hover states for interactive elements (Change link, Proceed to Payment button, Cancel Order link)

### Links

- Solution URL: [GitHub](https://github.com/Ismail-SWE/order-summary-component)
- Live Site URL: [GitHub Pages](https://ismail-swe.github.io/order-summary-component)

---

## My process

### Built with

- Semantic HTML5 markup
- CSS3
- Flexbox
- Google Fonts (Red Hat Display)
- BEM methodology
- CSS hover transitions

### What I learned

#### 1. `<button>` vs `<a>`

I learned when to use `<a>` vs `<button>`. Links (`<a>`) are for navigation to another page, while buttons (`<button>`) are for actions like submitting a form or triggering JavaScript. Using the correct element improves accessibility and SEO.

```html
<!-- Navigates to payment page — use <a> -->
<a class="btn--primary" href="#">Proceed to Payment</a>

<!-- Navigates to cancel page — use <a> -->
<a class="btn--ghost" href="#">Cancel Order</a>
```

#### 2. `min-height: 100vh` vs `min-height: 100%`

`100%` is relative to the parent element's height, which requires the parent to also have an explicit height set. `100vh` directly equals the full height of the viewport, making it much more reliable for full-page centering.

```css
body {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
}
```

#### 3. `overflow: hidden` on the card

Without `overflow: hidden`, the hero image overflows the card's rounded corners. Setting it on the card clips any child element that goes beyond the border radius.

```css
.card {
  border-radius: 20px;
  overflow: hidden;
}
```

#### 4. `display: block` on images

`<img>` is an inline element by default, which leaves a small gap (4–5px) below it. Setting `display: block` removes that unwanted space.

```css
.card__hero {
  width: 100%;
  display: block;
}
```

#### 5. `margin-right: auto` trick in Flexbox

When three elements are in a row, setting `margin-right: auto` on the middle element pushes all available space to its right side. This keeps the first and second elements close together while pushing the third element to the far right.

```css
/* Result: [img] --gap-- [plan__info] <---free space---> [Change] */
.plan__info {
  margin-right: auto;
}
```

#### 6. BEM Methodology

BEM (Block Element Modifier) is a naming convention that makes CSS more readable and maintainable.

```css
.card {}          /* block */
.card__body {}    /* block__element */
.card__title {}   /* block__element */
.btn--primary {}  /* block--modifier */
.btn--ghost {}    /* block--modifier */
```

#### 7. CSS `transition` and `cursor: pointer`

`transition` makes hover effects smooth instead of instant. `cursor: pointer` should be placed on the base class, not inside `:hover`, so the pointer cursor appears as soon as the user moves over the element.

```css
.btn--primary {
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.btn--primary:hover {
  background-color: hsl(245, 75%, 40%);
}
```

#### 8. When to use `rem` vs `px`

- `font-size`, `padding`, `gap` → `rem` — scales with the user's browser font size setting (better accessibility)
- `border-radius`, `box-shadow`, `width` → `px` — stays fixed regardless of font size

```css
.card__title {
  font-size: 1.75rem;  /* 28px */
}
.card__body {
  padding: 3rem;       /* 48px */
  gap: 1.5rem;         /* 24px */
}
.card {
  width: 450px;        /* px — stays fixed */
  border-radius: 20px; /* px — stays fixed */
}
```

#### 9. Google Fonts — `preconnect` and `Full axis`

`preconnect` tells the browser to establish a connection to the font server early, which speeds up font loading. Selecting `Full axis` loads all weights from 300 to 900 in a single request, so there's no need to select them individually.

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Red+Hat+Display:ital,wght@0,300..900;1,300..900&display=swap" rel="stylesheet">
```

#### 10. Unitless `line-height` is preferred

Using a unitless value for `line-height` is recommended because it scales proportionally with the font size of each element, avoiding unexpected inheritance issues.

```css
line-height: 1.65;   /* recommended */
line-height: 165%;   /* can cause inheritance issues */
```

#### 11. `background-position` for precise background placement

When using `background-size: cover`, the background image fills the entire viewport but may not be positioned where you want it. `background-position` takes two values — horizontal and vertical — to control exactly where the image sits. A negative vertical value shifts the image upward.

```css
body {
  background-image: url("./images/pattern-background-desktop.svg");
  background-size: cover;
  background-repeat: no-repeat;
  background-position: center -200px; /* horizontally centered, shifted 200px up */
}
```

### Continued development

In future projects, I want to focus on:

- **Responsive design** — using media queries to adapt layouts for different screen sizes
- **CSS custom properties** — managing colors and spacing with CSS variables
- **Accessibility** — learning more about ARIA roles and keyboard navigation
- **SCSS** — practicing nesting, variables, and mixins in real projects

### Useful resources

- [Google Fonts](https://fonts.google.com) - For loading the Red Hat Display font family
- [Frontend Mentor](https://www.frontendmentor.io) - For providing the design and challenge
- [MDN Web Docs - Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout) - Helped me understand Flexbox deeply
- [MDN Web Docs - CSS units](https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Values_and_units) - Helped me understand the difference between `rem`, `px`, and `vh`
- [MDN Web Docs - background-position](https://developer.mozilla.org/en-US/docs/Web/CSS/background-position) - Helped me position the background image correctly

---

## Author

- Frontend Mentor - [@Ismail-SWE](https://www.frontendmentor.io/profile/Ismail-SWE)
- GitHub - [@Ismail-SWE](https://github.com/Ismail-SWE)