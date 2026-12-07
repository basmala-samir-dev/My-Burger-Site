# My Burger: Restaurant Landing Page

A single-page restaurant site built with HTML and CSS. Dark theme, orange accents, one long scroll from the hero down to the order form, with the navigation jumping to each section.

**Live demo:** https://my-burger-site.vercel.app

## Sections
- Hero: full-bleed burger photo, "PREMIUM BURGER" headline, short description and two calls to action
- About: food photography next to the restaurant's story
- Menu: 12 dishes, four per row, each with photo, name, description and price
- Gallery: 6 photos with a hover overlay that reveals the dish name and an order button
- Reviews: 4 customer cards with avatar, name, five stars and a quote
- Order: form with name, phone, a meal dropdown, delivery address and a confirm button

## Tech stack
- HTML5, one index.html
- CSS3: grid layouts, flexbox, object-fit cover, hover transitions and overlays
- Font Awesome 6.5.0 from a CDN for the icons
- Google Fonts
- No JavaScript, no framework, no build step

## Run it locally
git clone https://github.com/basmala-samir-dev/My-Burger-Site.git
cd My-Burger-Site

Open index.html in a browser, or serve it with python3 -m http.server 8000 and visit http://localhost:8000

## Project structure
My-Burger-Site/
- index.html
- css/style.css
- images/ (food photos, gallery shots, review avatars)
- README.md

## Known limits
- The order form is not connected to anything yet: it needs a backend, a form service, or a WhatsApp/mailto handoff.
- The stylesheet requests the "Anton" font while the page loads "Bebas Neue", so the headline falls back to Impact.
- No media queries yet, so the layout is built for desktop widths.
- Menu prices are in dollars, and the dish names in the order dropdown do not match the menu cards one to one.
