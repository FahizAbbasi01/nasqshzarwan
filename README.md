# Naqsh Zarwan — Luxury Boutique Website

Black & gold boutique website for **Naqsh Zarwan** (women & baby girls, bridal & festive, custom stitching).

Live: https://nasqshzarwan.vercel.app/ — Vercel deploys automatically from `main`.

- `index.html` — the store: hero, categories, New In with filters, product view (colour, size, add to bag, wishlist), bridal banner, women & kids rails, custom stitching, FAQs, Instagram, WhatsApp updates, footer. Bag and wishlist are saved on the visitor’s phone and checkout sends the full order on WhatsApp.
- `card.html` — the earlier mobile digital visiting card
- `js/lenis.min.js` — smooth scrolling (Lenis, MIT licence)
- `images/thumb/` small card pictures (440 px WebP), `images/full/` large pictures (1000 px WebP)

## Add or edit a product
Find the `P` list near the bottom of `index.html`. Each product looks like:
`{id:'w10',cat:'Women',isNew:1,name:'...',note:'...',img:'w-my-dress.jpg'}`
Put `w-my-dress.webp` in both `images/thumb/` and `images/full/`. Add `fest:1` to show it under Bridal & Festive, `colors:[...]` for colour choices.

Orders go to WhatsApp +92 331 3243523.
