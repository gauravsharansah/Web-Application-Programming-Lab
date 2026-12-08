# Portfolio Website

A two-page static portfolio website built with plain HTML and CSS. It is part of the [Web Application Programming Lab](https://github.com/gauravsharansah/Web-Application-Programming-Lab) repository.

**Live demo:** [https://gauravsharansah.github.io/Web-Application-Programming-Lab/Portfolio/](https://gauravsharansah.github.io/Web-Application-Programming-Lab/Portfolio/) (registration page: [register.html](https://gauravsharansah.github.io/Web-Application-Programming-Lab/Portfolio/register.html))

## Pages

- **Home (`index.html`)** has a hero section, about and skills, project cards, and a contact form.
- **Register (`register.html`)** is a student registration form with a text field, email, a 10-digit phone number (validated with `pattern`), a program dropdown, and radio buttons.

## Structure

```
Portfolio/
├── index.html
├── register.html
├── style.css        # Shared, responsive stylesheet
└── images/
    └── profile.jpg
```

## Design Notes

- Plain HTML and CSS only, with no frameworks or libraries.
- One shared stylesheet, `style.css`.
- Responsive from **300px to 1440px**, using flexbox, CSS grid, and `min-width` media queries (mobile first).
- Breakpoints at 600px (tablet) and 1000px (desktop).

## Running

No installation or build step is needed. Open `index.html` in any modern browser.

To test responsiveness, open your browser's developer tools (`F12`) and use the device toolbar to resize the viewport.
