# Sea Feast

ملخص بالعربي: صفحة مطعم سيه فود واحدة على Bootstrap: كاروسيل، أكورديون، كروت أطباق وفوتر.

A single-page site for a seafood restaurant on Bootstrap 5: a fixed navbar with a menu dropdown and a login modal, a full-height image carousel, an about block with an accordion, four "specials" cards built from clipped background images, a menu grid, a team row, and a footer with contact details and link columns. `script.js` wires a Bootstrap toast and the copy-to-clipboard labels.

## Stack

- HTML in one file, `index.html`, about 1000 lines
- Bootstrap 5.3.3 from jsDelivr for the grid, navbar, carousel, accordion, modal and toast
- Font Awesome 6 copied locally as `css/all.css` with `webfonts/`
- About 190 lines of own CSS in `css/style.css`: the slant clip paths, the hover overlays on the specials cards, the fixed social icon rail
- Vanilla JavaScript in `script.js`

## Run it locally

```bash
git clone https://github.com/essamfoudadev/project3.git
cd project3
python3 -m http.server 8000
```

Open http://localhost:8000.

## What is deliberately out of scope

- One page only. The menu, reservations and contact are sections on it, not separate pages.
- Every nav link is `#`. Nothing links to another page.
- The login modal has the fields and no handler.

## Next

Split the menu and the reservations out into their own pages.
