# 4k.lc

photos live in `img/`, everything about them lives in `photos.json`.

## photos.json format

```json
{
  "photos": [
    {
      "file": "img/DSC02043.JPG",
      "seq": 8200,
      "medium": "digital",
      "camera": null,
      "tags": [],
      "caption": "",
      "date": null
    }
  ],
  "collections": [
    {
      "slug": "example",
      "title": "example collection",
      "text": "shown at the top of the collection page",
      "cover": "img/DSC02043.JPG",
      "photos": ["img/DSC02043.JPG"]
    }
  ]
}
```

- `seq` is the order: bigger = newer, shown first. new uploads take max seq + 100.
  gaps are deliberate so photos can be slotted between existing ones.
- `medium` is `"film"` or `"digital"` (drives the filter).
- `tags` drive the tag filter chips. `caption` shows under the photo.
- a collection's `photos` list is in display order (not seq order).
- filenames don't matter anymore — no prefix tricks needed.

## uploading (future pi site)

1. push the image into `img/`
2. append one entry to `photos` in `photos.json` with the next `seq`
3. optionally add the file to a collection's `photos` list

the site downscales client-side via weserv.nl, so upload full resolution.
