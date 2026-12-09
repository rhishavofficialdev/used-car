# Apex Motors – used-car marketplace (static prototype)
Open `index.html` (needs internet for Bootstrap/Chart.js CDNs). Admin: `login.html` → admin@cardealer.com / Admin@123 (demo only).
All data lives in localStorage (`uc_*` keys) seeded from `assets/js/data.js`; clear site data to reset.
`DB.all/find/save/del` in `data.js` is the single data layer – swap its bodies for REST calls when the Laravel API exists.
Car images are generated SVG placeholders; add photos to `assets/images/cars` and set `images` on cars to use them.
