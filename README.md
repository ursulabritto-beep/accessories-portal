# Accessories Price List

Lookup portal for the sales team: photo, name and retail price (US$).

## Publish

1. Create an empty repository on GitHub.
2. Under **Add file > Upload files**, first upload `index.html`, `products.js` and `README.md`, then click **Commit changes**.
3. Upload each folder, `photos-1` to `photos-5`, **one at a time**: GitHub accepts up to 100 files per upload.
4. Under **Settings > Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.

The site address appears on that same page after a few minutes.

## Update

- **Price:** open `products.js` on GitHub, click the pencil, change the number after `"price"` and commit. `null` hides the product; add a price and it appears again.
- **New product:** copy a line, change its details and upload the photo to one of the `photos-` folders.
- **Hide a category:** add its name to `HIDDEN_CATEGORIES` at the top of `products.js`, for example `["Books"]`.
- **Remove:** delete the product's line.

## Important

Do not upload the original spreadsheet to this repository: it contains costs, markups, trade prices and suppliers.
