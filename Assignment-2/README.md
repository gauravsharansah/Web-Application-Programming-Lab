# Assignment 2: Styling the Profile Page

The student profile page from [Assignment 1](https://github.com/gauravsharansah/Web-Application-Programming-Lab/tree/main/Assignment-1), now styled with an external stylesheet. It is part of the [Web Application Programming Lab](https://github.com/gauravsharansah/Web-Application-Programming-Lab) repository and is based on Lab 2.

**Live demo:** [https://gauravsharansah.github.io/Web-Application-Programming-Lab/Assignment-2/profile.html](https://gauravsharansah.github.io/Web-Application-Programming-Lab/Assignment-2/profile.html)

**Rules followed:** CSS only. No JavaScript, no Bootstrap, no inline `style` attributes and no `<style>` block. All styling comes from `style.css`.

## What Was Styled

- **Setup:** `style.css` is linked in the `head`, and `box-sizing: border-box` is applied to all elements with the `*` selector.
- **Typography and colours:** Arial with fallbacks, a `line-height` of 1.6, a light blue page background, dark text, and dark blue headings. The `h1` is larger than the `h2`.
- **Header and navigation:** the header is a dark blue banner with centred white text. The nav links are laid out in a row with Flexbox, centred, with a gap and padding and no underline. They change colour on hover.
- **Box model:** every section is a white card with a border, rounded corners, padding and a bottom margin. The `main` area is limited to 800px and centred with `margin: auto`. The photo is round (`border-radius: 50%`).
- **Flexbox layout:** the hobbies and goals lists sit side by side on a wide window and wrap onto separate lines on a narrow one (`flex-wrap` and `flex: 1 1 250px`).
- **Table:** joined borders (`border-collapse`), padding in the cells and a coloured header row.
- **Form:** text fields, the dropdown and the textarea use a `field` class, so the radio buttons and checkboxes are not stretched. The fields have padding, a border and rounded corners, and change colour on `:focus`. The Send button is styled and changes on hover.

## HTML Changes from Assignment 1

Only the changes allowed by the assignment were made:

- Added the `<link>` to `style.css` in the `head`.
- Added `class` attributes (`tagline`, `profile-photo`, `lists`, `list-box`, `form-row`, `field`, `send-btn`).
- Wrapped each heading and list in the Interests section in its own `div`, inside one parent `div`.
- Removed the `|` characters between the nav links.

## Structure

```
Assignment-2/
├── Assignment-2.pdf    # Assignment instructions
├── README.md
├── profile.html
├── style.css
└── images/
    └── profile.jpg
```

## Running

No installation or build step is needed. Open `profile.html` in any modern browser. To test the Flexbox layout, make the browser window narrower and check that the hobbies and goals lists stack.
