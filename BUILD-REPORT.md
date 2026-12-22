# Melo Burger — Vero website handoff
Prepared December 21, 2026. Prospect preview, not a published or owner-approved site.

## Creative direction
The first screen identifies the 24-hour Inglewood burger spot through the supplied illuminated storefront, the red/yellow signage and a direct ordering action. The memorable moment is the night-to-day corner story, including the illustrated postcard. The visual system uses warm cream, deep sign red, yellow accents, editorial serif type and clear sans-serif navigation; motion is designed to evoke a menu book and passing storefront rather than a generic restaurant template.

## Built
Single-page site in DOM order: hero, proof strip, five-card featured fan, eight-category menu book, three-card storefront story, illustrated postcard, four-image gallery, platform rating and review links, visit card, final order CTA, footer. Sticky desktop nav and mobile order bar. Native ordering dialog, keyboard tabs, carousel controls, swipe/drag, reduced-motion fallbacks, and local media. No cart, checkout or tracking. Menu data editable in data.js; no admin CMS included.

## Catalog
90 named entries across 8 categories; 3 item-level supplied photos and 87 named fallback tiles. Five featured photos are used for category/offer discovery. Repeated featured entries are represented only once in the menu. Burger-only items and separately priced combo variants are intentionally separate. Exact normalized-name duplicates in final data: 0. Generic Burrito and named meat-specific burritos may overlap; confirm whether these are selectable variants rather than separately listed dishes. Catalog is a best-effort merge of current and older indexed listings, not a certified complete current menu. No independently downloaded platform item photos were available. Several menu descriptions are abbreviated from listed ingredients; items without reliable descriptions show name and price only.

## Fact sources
- Name, phone, address and hours: supplied brief and https://www.restaurantji.com/ca/inglewood/melo-burger-/ ; https://www.yelp.com/biz/melo-burger-inglewood corroborates location and hours.
- Current indexed menu, price snapshot (Dec 21): https://www.ubereats.com/store/melo-burger/HecSBEZOXeeWnIWAm6WEwg?undefined=subscription and https://www.ubereats.com/store/melo-burger-10003-s-inglewood-ave/HecSBEZOXeeWnIWAm6WEwg (yesterday's index). Older supplementary items: https://postmates.com/store/melo-burger-10003-s-inglewood-ave/HecSBEZOXeeWnIWAm6WEwg and https://www.ubereats.com/store/melo-burger-10003-s-inglewood-ave/HecSBEZOXeeWnIWAm6WEwg?diningMode=DELIVERY .
- Rating displayed: Uber Eats 4.5 / 5, 1,000+ ratings, from readable listing. A newer index showed 4.6; refresh at launch. Not a Google rating.
- Ordering chooser: DoorDash exact pickup URL supplied by user (not verified live); Uber Eats readable alternate listing above; Postmates and Grubhub indexed listings matched address, live checkout untested. Grubhub: https://www.grubhub.com/restaurant/melo-burgers-10003-s-inglewood-ave-inglewood/15781016 . The DoorDash link is retained in this prospect preview at user request; remove it before publication if the owner cannot verify it. Exact URL is in data.js.
- Social links: supplied Instagram and Facebook; Yelp opened. Google map and review-search links are generated from confirmed address; direct Google review URL not supplied.
- Existing website https://melo-burger.shop/ returned a domain auction page; excluded from ordering chooser.

## Assets
A: Main image 2.webp → night.webp (first paint hero; 1360×807), with 900w and 600w responsive derivatives. B: unnamed (1) → burger.webp; (2) → chicken.webp; (3) → street.webp; (4) → burrito.webp; (6) → shrimp.webp; unnamed.webp → asada.webp. C: unnamed (7) → sign.webp. E: Main HERO Image.webp → postcard.webp (348×348; intentionally kept small as a framed illustration). F: unnamed (5) excluded, casual car photo with hands. No generated replacements or claimed 4K upgrades; the original assets are used where appropriate. Confirm permission for public use of all imagery, including the illustration and food photos.

## Needs owner confirmation
- DoorDash store and pickup: https://www.doordash.com/store/melo-burger-inglewood-52507451/ and supplied pickup URL could not be opened. Paste store/menu screenshots with price and photos, and test link on a phone.
- Uber Eats, Postmates and Grubhub: direct source pages had access limits; indexed versions matched address. Confirm live ordering links, current items, modifiers, prices and availability. Provide export/screenshots of the complete menu including shakes/malts and other unlisted products.
- Price conflicts: current vs older listing examples include Bacon Cheeseburger $12.31 vs $12.00, Western Bacon Cheeseburger $13.69 vs $12.52, Hamburger $9.99 vs $7.50, Double Cheeseburger $13.90 vs $11.00, Grilled Chicken Sandwich Special $18.80 vs $16.25, Club Sandwich Special $19.91 vs $17.43, Pastrami Sandwich Special $20.91 vs $17.75, Asada Fries $18.80 vs $15.75, Carne Asada Plate $22.90 vs $18.32, Taquito Plate $17.20 vs $15.75, Nachos Supreme $18.60 vs $15.90, French Toast/Pancake Special $14.80 vs $13.50, Big Breakfast $18.90 vs $16.98, Breakfast Sandwich $11.90 vs $10.40, Chicken Breast and Eggs $18.40 vs $16.87, Omelette $18.60 vs $17.82, Machaca $18.35 vs $17.80, Large Fries $6.99 vs $6.50, Bacon Cheeseburger Combo $17.35 vs $14.76, Pastrami Burrito $18.50 vs $16.47, 4 Small Taco Special $15.99 vs $12.99. Current online prices prioritized where available; prices not guaranteed. Confirm whether large/small chili cheese fries supersede the unsized version; catalog uses the two sized variants.
- Restaurantji gave reviews without reviewer names, Yelp did not expose individual star values in accessible text. Review cards omitted rather than inventing attribution or stars; supply 6–10 approved real review excerpts with reviewer name, month/year, source, star rating and direct review link. Confirm Google listing/reviews URL and current rating.
- Facebook access blocked and Instagram inaccessible directly. Confirm account ownership and URLs.
- Confirm the supplied food photos' exact dish matches (grilled chicken sandwich special, shrimp dinner and asada fries) and provide the remaining item photos. Category photos do not assert a specific burger or burrito variant.
- Confirm official logo asset; current header is a typographic wordmark styled after signage, not an official logo file.
- Confirm website domain ownership and deployment target. No hosting configured.

## QA
Chromium rendered the self-contained preview at 1440×900 and 390×844; hero loaded, desktop ordering dialog opened, four ordering choices rendered, Escape closed it, Burgers tab rendered 11 rows, carousel advanced, no page errors in tested flow, and mobile viewports at 320, 390 and 768px had no horizontal overflow. External checkout, Safari/Firefox, full WCAG audit and real device testing remain pending. Book uses a 3D page-turn transition rather than a physical curl; reviews marquee is intentionally absent pending usable review content. No CMS or 4K image generation included.

First check: on mobile, verify the storefront photo appears immediately, then tap Order online and test each platform for the correct Inglewood address.
