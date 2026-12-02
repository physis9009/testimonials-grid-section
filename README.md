# Frontend Mentor - Testimonials grid section solution

This is a solution to the [Testimonials grid section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/testimonials-grid-section-Nnw6J7Un7).

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Links

- Solution URL: https://github.com/physis9009/testimonials-grid-section.git
- Live Site URL: https://physis9009.github.io/testimonials-grid-section/

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow

### What I learned

- Not setting `min-width` on `body` to avoid horizontal overflow caused by the scrollbar.
- Using `position: relative` with `z-index` on cards to keep them from being obscured by shadows.
- Using `position: relative` with `z-index` on text so it stays above the background image.

```css
body {
  min-height: 100vh; /* 不设置min-width, 避免因出现scroll-bar导致横向溢出 */
}

.card {
  /* 避免卡片被阴影遮蔽 */
  position: relative;
  z-index: 1;
}

.card > p:nth-child(2) {
  /* 使文字浮于图片上方 */
  position: relative;
  z-index: 2;
}
```
