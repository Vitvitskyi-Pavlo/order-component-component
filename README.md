# Frontend Mentor - Order summary card solution

This is a solution to the [Order summary card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/order-summary-component-QlPmajDUj).

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover states for interactive elements (`Change` link, `Proceed to Payment` button, and `Cancel Order` link)

### Screenshot

![Order summary card preview](./images/screenshot.png)

### Links

- Solution URL: [Frontend Mentor Solution](https://www.frontendmentor.io/solutions/your-solution-link)
- Live Site URL: [Live Demo](https://your-live-site-url.netlify.app)

## My process

### Built with

- Semantic HTML5 markup (`<main>`, `<header>`, `<footer>`)
- CSS custom properties (`:root` variables)
- Flexbox (card layout, plan row alignment, and action buttons)
- Mobile-first workflow using relative `rem` units
- [Google Fonts](https://fonts.google.com/) – Red Hat Display (`500`, `700`, `900`)

### What I learned

- **Full-bleed hero image with rounded corners:** Applied `overflow: hidden` and `border-radius` to `<main>` while grouping the text, plan box, and buttons inside a separate `.card-content` wrapper so the top illustration stays flush with the card edges without losing internal padding below.
- **Flexible plan row alignment:** Used `display: flex` with `align-items: center` and `margin-left: auto` on the `.change-btn` link to keep the music icon and plan details grouped on the left while pushing the action link cleanly to the right edge.
- **Interactive states & visual depth:** Styled the primary CTA button with layered `box-shadow` values and smooth CSS `transition` effects for `:hover` states.
