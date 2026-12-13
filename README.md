# Sea Feast

ملخص بالعربي: صفحة مطعم سيه فود واحدة على Bootstrap: كاروسيل، أكورديون، كروت أطباق وفوتر، ولسه فيها كريدت مصممة تانية لازم يتشال.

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

## Before using this as a work sample

The footer still reads "© 2025 FoodExpress. All Rights Reserved. Designed By Eng/ Mariam Hagras", and the hero and specials images come from that same template. Replace the credit line and the artwork before this page goes anywhere as your own work: the name in the markup is another designer's.

## What is deliberately out of scope

- One page only. The menu, reservations and contact are sections on it, not separate pages.
- Every nav link is `#`. Nothing links to another page.
- The login modal has the fields and no handler.

## Known issues

- `index.html` loads `js/bootstrap.min.js` and `js/script.js`, but there is no `js/` folder: `script.js` sits in the root. So the toast and the copy buttons do nothing. Bootstrap's own bundle is loaded from the CDN as well, which is why the carousel and the accordion still work.
- The brand is inconsistent: the title says Sea Feast, the navbar says Urban Bite, the footer says FoodExpress.

## Next

Pick one name and one credit, move the script tag to `script.js` in the root, and split the menu and the reservations out into their own pages.
