# John Vincent Caalim - Portfolio Website

A clean, accessible, and responsive portfolio website built with semantic HTML and modern CSS (no JavaScript). This project demonstrates best practices in web development, including accessibility, responsive design, a dark theme, and maintainable code.

## Features

- **Semantic HTML5** for better accessibility and SEO
- **Mobile-first** responsive design
- **Accessibility** features including:
  - Skip to main content link
  - Proper heading hierarchy
  - Sufficient color contrast (dark theme, WCAG AA)
  - Focus indicators for keyboard navigation
  - Meaningful alt text for images
- **Modern CSS** with custom properties (variables)
- **BEM methodology** for maintainable CSS
- **Print styles** for better printing experience
  
## Lab Overview (No JS / One Page)

This repository fulfills the lab requirements:

- One page only: `index.html` plus a single stylesheet `css/styles.css`
- No JavaScript, frameworks, or CSS libraries
- Clean folder structure with relative paths
- Passes W3C HTML/CSS validation with 0 errors (see Validation)

## Project Structure

```
PROJECT/
├── index.html          # Main HTML file
├── css/
│   └── styles.css      # All styles
├── assets/             # For images and other assets
└── README.md           # This file
```

## How to Open / View

1. Clone this repository or download the files
2. Open `index.html` in any modern web browser

## Content Sections

- Header: Site title (your name) and navigation with a visible skip link
- Main:
  - About: short bio (2–3 sentences) + image with meaningful alt
  - Projects: 2–3 project cards (title, short description, “View” link)
- Footer: contact line with email link and current year

## Accessibility Notes

Designed with accessibility in mind. Highlights:

- Semantic HTML landmarks (`header`, `nav`, `main`, `section`, `footer`)
- Meaningful alt text for the About image
- Skip link to jump to main content
- Visible focus states (no `outline: none`)
- Dark theme with WCAG AA text contrast
- Responsive layout that adapts from mobile up to desktop

### Images and Fallbacks

- Primary: `assets/profile.svg` (vector, accessible, small)
- Fallback: `assets/profile.png` (optional). If you add this file, older tools that don't render SVG will display it automatically via the `<picture>` element in `index.html`.

## Browser Support

The website is tested and works well in all modern browsers including:
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Customization

To customize this portfolio for your own use:

1. Update the content in `index.html` with your personal information
2. Replace the placeholder image in the `assets` folder with your own
3. Update the color scheme by modifying the CSS variables in `css/styles.css`

## Validation

This project targets zero errors in W3C validators:

- HTML: validate `index.html` via the W3C HTML Validator
- CSS: validate `css/styles.css` via the W3C CSS Validator

If you change content, re-run validators to ensure compliance.

## Submission

If using GitHub:

1. Push to a public repository
2. (Optional) Enable GitHub Pages (Settings → Pages → Deploy from `main` / `/root`)
3. Submit:
   - Repository URL
   - Live Site URL (if published)
   - A brief note on what you improved for accessibility

## License

This project is open source and available under the [MIT License](LICENSE).

---

Created with ❤️ for accessible web development
