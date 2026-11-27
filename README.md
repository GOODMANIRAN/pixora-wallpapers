# PIXORA Wallpapers

Repository for the online wallpaper catalog used by the PIXORA Android app.

## CDN endpoints

- Catalog: https://cdn.jsdelivr.net/gh/GOODMANIRAN/pixora-wallpapers@main/wallpapers.json
- Example image: https://cdn.jsdelivr.net/gh/GOODMANIRAN/pixora-wallpapers@main/Wallpapers/Nature/example.webp

The app should read the catalog first, then load wallpaper images on demand. Do not bundle the full image collection in the APK.

## Folder structure

```
wallpapers.json
Wallpapers/
  Nature/
  Anime/
  Gaming/
  Cars/
  Space/
  Abstract/
  Minimal/
  AMOLED/
  Architecture/
ASSET_LICENSES.md
```

## Add a wallpaper

1. Open the matching folder under `Wallpapers/`.
2. Upload a reasonably compressed `.webp`, `.jpg`, or `.png` image. Prefer WebP.
3. Add an entry for it in the matching category's `wallpapers` array in `wallpapers.json`.
4. Use the exact filename, including its extension, in the `file` field.
5. Record the image's source and license in `ASSET_LICENSES.md`.

Example catalog entry:

```json
{
  "id": "nature-001",
  "title": "Green Mountains",
  "file": "green-mountains.webp",
  "thumbnail": "green-mountains.webp",
  "source": "https://example.com/original-page",
  "license": "CC0-1.0"
}
```

The example is a schema illustration, not an actual wallpaper. Replace the example values with verified information.

## Image guidelines

- Use portrait images suitable for phone screens; 9:16 is a useful target.
- Prefer WebP and keep file sizes modest for mobile data usage.
- Use descriptive, lowercase filenames with hyphens.
- Never upload images just because they can be downloaded. Confirm that their license permits redistribution and keep attribution when required.
- Do not assume that images found through a search engine, Pinterest, or a wallpaper website are free to redistribute.

## License

The MIT license in this repository applies only to repository documentation and configuration files where applicable. It does **not** grant rights to wallpaper images. Each image remains subject to its own recorded license and copyright.
