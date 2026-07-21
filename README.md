# For Shivani — a little site from Paramjeet

A single-file, no-build personal tribute website with hash-based routing across 5 pages: Home, About Us, Gallery, Love Notes, Messages.

## Run it
No install needed for viewing — just open `index.html` in a browser.
For a local dev server with live reload, use the terminal commands provided separately.

## Customize
1. Replace `Paramjeet` and `Shivani` throughout `index.html` (search-and-replace).
2. Replace `REPLACE_WITH_IMAGE.jpg` with a real photo — either:
   - Put your photo in `/assets/photo.jpg` and change the `src` to `assets/photo.jpg`, or
   - Base64-encode it and use a `data:image/jpeg;base64,...` URI directly in `src`.
3. Edit any text marked `<!-- EDIT ME -->` or `// EDIT ME`.
4. To go from 5 pages to 4: edit the `pages` array near the top of the `<script>` block, and merge or remove the matching `<section>`.

## Structure
```
love-site/
  index.html      <- the whole site (start here)
  assets/         <- put photo.jpg here
  README.md
```

## Privacy note
This is meant to be a private, respectful gift. Don't publish it publicly without the recipient's knowledge/consent.
