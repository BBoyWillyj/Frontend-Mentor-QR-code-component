# Frontend Mentor - QR code component solution

This is my solution to the Frontend Mentor "QR code component" challenge: https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H.

## Table of contents

- [Overview](#overview)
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

### Screenshot

![](./images/screenshot.svg)

(Replace the image above with your project screenshot or remove this section.)

### Links

- Solution URL: https://your-solution-url.com
- Live Site URL: https://your-live-site-url.com

## My process

### Built with

- Semantic HTML5
- Modern CSS (Flexbox and Grid)
- CSS custom properties for theme values
- Mobile-first responsive workflow

### What I learned

- Creating a reusable card component with centered content using Flexbox and a simple responsive pattern.
- Using CSS custom properties to keep colors and spacing consistent and easy to tweak.
- Designing mobile-first then scaling up: small-screen layout is the base, larger screens add spacing.
- Practical lessons in image optimization for small components (exporting a tight-cropped QR image and compressing for web).

Code snippets:

```html
<main class="card">
	<img src="./images/qr-code.png" alt="QR code for the frontend mentor challenge" class="card__image">
	<h1 class="card__title">Improve your front-end skills</h1>
	<p class="card__desc">Scan the QR code to visit Frontend Mentor and improve your projects.</p>
</main>
```

```css
.card {
	--card-bg: hsl(0, 0%, 100%);
	display: flex;
	flex-direction: column;
	gap: 1rem;
	padding: 1.5rem;
	background: var(--card-bg);
	border-radius: 16px;
	box-shadow: 0 8px 20px rgba(11, 23, 42, 0.07);
	max-width: 320px;
}
```

### Continued development

- Improve accessibility (keyboard focus states, more descriptive ARIA where appropriate).
- Add subtle micro-interactions (hover/press states) while preserving simplicity.
- Extract color tokens and spacing into a theme file for reuse across projects.
- Add automated visual regression checks if this becomes part of a larger component library.

### Useful resources

- MDN Web Docs — HTML and CSS reference: https://developer.mozilla.org/
- CSS-Tricks — Flexbox and Grid guides: https://css-tricks.com
- Frontend Mentor — challenge and community solutions: https://www.frontendmentor.io

### AI Collaboration

- Tools used: GitHub Copilot for phrasing suggestions and local drafting.
- How used: Assisted with README phrasing and brainstorming concise learning notes.
- What worked: Quick iterations on wording and structure. I validated technical details locally.

## Author

- Name - Your Name (https://www.your-site.com)
- Frontend Mentor - @yourusername (https://www.frontendmentor.io/profile/yourusername)
- Twitter - @yourusername (https://www.twitter.com/yourusername)

## Acknowledgments

- Thanks to Frontend Mentor for the design prompt and community feedback.
- Inspiration and patterns adapted from public CSS layout guides and small component examples.
