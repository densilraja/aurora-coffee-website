# Aurora Coffee Website

A responsive landing page for a fictional coffee brand, Aurora, built with plain HTML and
CSS and no JavaScript or frameworks.

<!-- TODO(Densil): add a screenshot of the page, and the live link if you host it (for example on GitHub Pages). -->

## Sections

- **Hero:** brand header, navigation and the main call to action
- **Features:** Sustainably Sourced, Artisan Roasted, Perfectly Crafted, Made for Moments
- **Collection:** House Blend, Single Origin, Dark Roast and Brewing Essentials
- **Story and journal:** the brand story and journal entries
- **Testimonial:** a customer quote
- **Newsletter:** sign-up form (front end only; it isn't connected to a mailing service)
- **Footer:** links and a second sign-up form

## Tech

| Part | Used |
| --- | --- |
| Markup | Semantic HTML5 (`index.html`) |
| Styles | Hand-written CSS (`style.css`) with Flexbox and Grid |
| Fonts | Cormorant Garamond and Poppins from Google Fonts |
| Responsive | Breakpoints from 1400px down to 600px, so the layout works on desktop, tablet and phone |

## Files

```
index.html    # page markup
style.css     # all styles and media queries
img/          # product packs, icons, logo and decorative images
```

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
git clone https://github.com/densilraja/aurora-coffee-website.git
cd aurora-coffee-website
python3 -m http.server 8000
```

Then go to `http://localhost:8000`.
