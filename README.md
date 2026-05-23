# Frontend Mentor - Four card feature section solution

This is my solution to the [Four card feature section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/four-card-feature-section-weK1eFYK). The goal of this project is to recreate the provided design with accurate layout, spacing, typography, and responsive behavior.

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
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Screenshot

![](./design/desktop-preview.jpg)

### Links

- Solution URL: [Add your Frontend Mentor solution URL here](https://www.frontendmentor.io)
- Live Site URL: [Add your deployed site URL here](https://example.com)

## My process

### Built with

- Semantic HTML5 markup (inside Vue template)
- Vue 3 (single-file component structure)
- CSS custom properties
- CSS Grid for desktop card positioning
- Mobile-first responsive workflow

### What I learned

This project helped me improve layout precision and responsive planning.

- I practiced translating design references into reusable spacing and typography values.
- I used CSS Grid positioning to match the unique 4-card desktop arrangement.
- I reinforced proper use of decorative images with `alt=""` and `aria-hidden="true"`.
- I learned to manage static assets correctly in a Vue CLI project structure.

Example of the desktop card arrangement logic:

```css
@media (min-width: 48rem) {
  .feature-grid {
    grid-template-columns: repeat(3, minmax(16.875rem, 1fr));
    align-items: center;
  }

  .feature-card--cyan,
  .feature-card--blue {
    grid-row: 1 / span 2;
  }

  .feature-card--red {
    grid-column: 2;
    grid-row: 1;
  }

  .feature-card--orange {
    grid-column: 2;
    grid-row: 2;
  }
}
```

### Continued development

In future frontend challenges, I plan to focus on:

- Improving pixel-perfect matching workflow across mobile and desktop breakpoints
- Strengthening accessibility checks beyond the required baseline
- Building a more consistent personal checklist for asset paths, spacing, and alignment before final submission

### Useful resources

- [Frontend Mentor](https://www.frontendmentor.io) - Great platform for practicing realistic UI implementations.
- [MDN - CSS Grid Layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout) - Helpful reference for card grid placement.
- [MDN - Responsive design](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Responsive_Design) - Useful for validating mobile-first decisions.

### AI Collaboration

No AI tools were used in creating this project.

## Author

- Frontend Mentor - [@rafi983](https://www.frontendmentor.io/profile/rafi983)

## Acknowledgments

Thanks to Frontend Mentor for the challenge and design resources.
