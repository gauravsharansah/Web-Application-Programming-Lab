# Google Home Page Clone

A single-page copy of the Google home page (light mode only), built with plain HTML and CSS as a lab exercise. It is part of the [Web Application Programming Lab](https://github.com/gauravsharansah/Web-Application-Programming-Lab) repository.

**Live demo:** [https://gauravsharansah.github.io/Web-Application-Programming-Lab/Website/](https://gauravsharansah.github.io/Web-Application-Programming-Lab/Website/)

## Page

- **Home (`index.html`)** has the top bar (Gmail, Images, apps icon, Sign in button), the Google logo, a rounded search box with search, voice and image icons, the "Google Search" and "I'm Feeling Lucky" buttons, a language line, and the footer links.

## Structure

```
Website/
├── index.html
└── style.css        # Stylesheet for the page
```

## Design Notes

- Plain HTML and CSS only, with no frameworks or libraries.
- The logo is made of coloured text letters, and the icons are inline SVG, so no image files are needed.
- Layout uses flexbox; the footer stays at the bottom of the page.
- Hover effects on the search box, buttons and links match the original page.
- The search form submits to `https://www.google.com/search`, so the "Google Search" button performs a real search.

## Running

No installation or build step is needed. Open `index.html` in any modern browser.
