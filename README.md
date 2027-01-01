# PriceFinder UK — Version 3 preview

## What changed
- Groups each sample product with multiple retailer offers.
- Shows item price, delivery cost and total price for each retailer.
- Highlights the lowest total offer.
- Search can match product names and retailer names.
- Category filters and sorting remain available.
- Mobile-first layout with a compare-details panel.

## Important
All products, retailers and prices in this preview are illustrative demo data. They are not live retailer listings, stock checks or current prices. No affiliate links, Awin feeds, tracking or retailer APIs are connected.

## Install on GitHub Pages
1. Download and unzip this pack.
2. Open your existing `pricefinder` GitHub repository.
3. Upload/replace `index.html`, `manifest.webmanifest`, `service-worker.js`, and `icon.svg` in the repository's main/root folder.
4. Commit the changes.
5. Open `https://pricefinderuk.github.io/pricefinder/?v=4` in Safari to refresh the version.
6. If the old version remains, close the tab and reopen the link, or clear the website data for the site in Safari settings.

## Next technical stage
Replace the illustrative `products` array in `index.html` with a normalised product/offer data source. An eventual Awin adapter should only ingest feeds for advertisers that have approved the publisher and permitted the relevant feed/comparison use. Store retailer product IDs, product identifiers (such as GTIN/EAN where available), price, delivery, availability, product URL, feed timestamp and affiliate tracking URL. Recheck feed freshness and advertiser terms before displaying offers.
