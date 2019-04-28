# Overview

The content structure of [zero-waste-love/app](https://github.com/zero-waste-love/app) is broken down into three key areas—`./data/`, `./locales/`, and [Shopify Admin](https://zero-waste-love.myshopify.com/admin).

## Data

The `data` directory is responsible for things like site structure (e.g. which `subCategory` belongs to which `category`), page color settings, and image sources. `./data/navigation.js` controls which topics appear on the homepage.

### Topic

Key | Value
--- | ---
`handle` | A standardized naming convention to reference content by (e.g. `bathroom`, `living-room`).
`color` | The primary global color value (e.g. `#B6D7D8`).
`imageHero` | The filename of hero image in `./assets/` (e.g. `svg/bodyHero.svg`).
`imageIcon` | The filename of icon image in `./assets/` (e.g. `svg/bodyIcon.svg`).
`category` | A collection of `handle` values from `.data/category` (e.g. `body`, `dental`).

Example data:
```json
{
  "handle": "bathroom",
  "color": "#B6D7D8",
  "imageHero": "",
  "imageIcon": "",
  "category": [
    "body",
    "dental",
    "face"
  ]
}
```

### Category

Key | Value
--- | ---
`handle` | A standardized naming convention to reference content by (e.g. `body`, `dental`).
`subCategory` | A collection of `handle` values from `.data/subCategory` (e.g. `floss`, `mouth-wash`).

Example data:
```json
{
  "handle": "body",
  "subCategory": [
    "floss",
    "mouth-wash",
    "tooth-brush"
  ]
}
```

### Subcategory

Key | Value
--- | ---
`handle` | A standardized naming convention to reference content by (e.g. `floss`, `mouth-wash`).
`imageHero` | The filename of hero image in `./assets/` (e.g. `svg/flossHero.svg`).
`imageIcon` | The filename of icon image in `./assets/` (e.g. `svg/mouthWashIcon.svg`).

Example data:
```json
{
  "handle": "floss",
  "imageHero": "",
  "imageIcon": ""
}
```

## Locales

The `locales` directory is responsible for language specific, site wide copy. This covers thing like link text, page title, and body copy. Supported languages are denoted by filename, using [ISO Language Code](https://www.w3schools.com/tags/ref_language_codes.asp) as naming convention (e.g. `en.json` for English, `de.json` for German).

### Examples

Key | Value
--- | ---
`bathroom` | The example of `bathroom` is reference to a `handle` value (e.g. `body`, `tooth-paste`).
`title` | The subject of the content (e.g. `Bathroom`, `Toothpaste`).
`body` | The copy or content of the subject (e.g. `Reducing waste in...`).

Example data:
```json
{
  "links": {
    "home": "Home",
    "share": "Share"
  },
  "index": {
    "title": "Lets get started",
    "body": "Mingle around and find alternatives for..."
  },
  "topic": {
    "bathroom": {
      "title": "Bathroom",
      "body": "Reducing waste in the bathroom is one of the..."
    }
  },
  "category": {
    "body": {
      "title": "Body",
      "body": "Body testing"
    }
  },
  "subCategory": {
    "tooth-paste": {
      "title": "Toothpaste",
      "body": "Alternative toothpastes are available as paste..."
    }
  }
}
```