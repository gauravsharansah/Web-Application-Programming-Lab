# Assignment 1: Student Profile Page

A one-page student profile built with **plain HTML only** (no CSS, no JavaScript). It is part of the [Web Application Programming Lab](https://github.com/gauravsharansah/Web-Application-Programming-Lab) repository and is based on Lab 1.

**Live demo:** [https://gauravsharansah.github.io/Web-Application-Programming-Lab/Assignment-1/profile.html](https://gauravsharansah.github.io/Web-Application-Programming-Lab/Assignment-1/profile.html)

The page looks plain on purpose. The goal is correct, semantic HTML5 structure.

## What the Page Contains

- **Page skeleton:** `<!DOCTYPE html>`, `lang`, `charset`, `viewport` meta tag and a meaningful `title`.
- **Semantic structure:** `header`, `nav`, `main` with four `section`s (`about`, `education`, `interests`, `contact`) and a `footer`.
- **Headings:** one `h1` (my name), one `h2` per section, and `h3` only inside a section.
- **Links:** nav links that jump to each section, an outside link (MDN Web Docs) that opens in a new tab with `rel="noopener"`, and a "Back to top" link in the footer.
- **Image:** my photo in the About section, with `alt` text and a `width`.
- **Table:** an Education table with `thead`, `tbody` and `th` cells.
- **Lists:** an unordered list of hobbies and an ordered list of semester goals.
- **Contact form:** uses `method="post"`, and every input has a `label` linked by `for` and `id`.
  - Full name (text, required)
  - Email (email type, required)
  - Phone (tel type, exactly 10 digits using `pattern`, required)
  - Gender (three radio buttons in one group, inside a `fieldset` with a `legend`)
  - Program (dropdown with an empty "-- Select --" first option, required)
  - Interests (three checkboxes inside a `fieldset` with a `legend`)
  - Message (`textarea`) and a Send button

## Structure

```
Assignment-1/
├── Assignment-1.pdf    # Assignment instructions
├── README.md
├── profile.html
└── images/
    └── profile.jpg
```

## Running

No installation or build step is needed. Open `profile.html` in any modern browser, or use the Live Server extension in VS Code.
