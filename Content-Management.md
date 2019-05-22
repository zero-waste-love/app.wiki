# Overview

The content structure of [zero-waste-love/app](https://github.com/zero-waste-love/app) is broken down into three key areas—[data](https://github.com/zero-waste-love/app/tree/master/data), [locales](https://github.com/zero-waste-love/app/tree/master/locales), and [Shopify Admin](https://zero-waste-love.myshopify.com/admin).

## Data

The `data` directory is responsible for things like site structure (e.g. which `subCategory` belongs to which `category`), page color settings, and image sources. `./data/navigation.js` controls which topics appear on the homepage.

### Topic

Key | Value
--- | ---
`handle` | A standardized naming convention to reference content by (e.g. `bathroom`, `living-room`).
`color` | The primary global [rgb](https://developer.mozilla.org/en-US/docs/Glossary/RGB) color value (e.g. `255, 255, 255`).
`imageHero` | The filename of hero image in `./assets/` (e.g. `svg/bodyHero.svg`).
`imageIcon` | The filename of icon image in `./assets/` (e.g. `svg/bodyIcon.svg`).
`category` | A collection of `handle` values from `.data/category` (e.g. `body`, `dental`).

Example data:
```json
{
  "handle": "bathroom",
  "color": "255, 255, 255",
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

## Shopify Admin

The use of [Shopify Admin](https://zero-waste-love.myshopify.com/admin) is only concerned with creating, updating, or deleting _Pins_. _Pins_ will be referred to as _Products_, when concerning Shopify.

### Products

The [Products](https://zero-waste-love.myshopify.com/admin/products) section is a large catalog to organize _Pins_ (e.g. blogs, products, shops). The strategy is to leverage the dynamic querying of products by tag(s).

### Product Configuration

The following fields are required: **Title**, **Description**, **Images**, **Product availability**, **Organization**, **Tags**.

**Title:** The subject of the content (e.g. `DIY Toothpaste`, `Limelight`).

**Description:** The following key / value pair must be inserted into a [table](https://help.shopify.com/en/manual/productivity-tools/rich-text-editor#insert-tables-with-the-rich-text-editor-desktop-specific). 

Key | Value
--- | ---
`author` | The title or name of origin (e.g. `Lush`, `happybrush`).
`authorWebsite` | The [url](https://en.wikipedia.org/wiki/URL) of origin  (e.g. `https://nowaste.com`, `https://www.gozero.com/blog`).
`body` | The copy or content of the subject (e.g. `Best waste saver...`).

**Images:** The accompanying image. Note: Only the first image is used.

**Product availability:** Click _Manage_ and confirm _Storefront_ is checked.

**Organization:** _Product type_ value must match a subCategory `handle` (e.g. `tooth-paste`, `floss`).

**Tags:** Consistent tagging conventions allows for the dynamic querying of products specific to user preference.

Key | Value
--- | ---
`lang__` | The [ISO Language Code](https://www.w3schools.com/tags/ref_language_codes.asp) of content (e.g. `lang__en`, `lang__de`).
`country__` | The [ISON Country Code](https://www.w3schools.com/tags/ref_country_codes.asp) of product location (e.g. `country__us`, `country__de`).
`source__` | The physical presence of product, either `online` or `local` (e.g. `source__online`, `source__local`).
`type__` | The category of product (e.g. `type__shop`, `type__diy`).