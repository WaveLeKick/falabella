[Falabella](https://apify.com/datasaurus/falabella?fpr=data)

# Falabella Scraper

Scrapes product listings from Falabella — the largest retail chain in South America.

Supported countries:

- 🇨🇱 **Chile** — `falabella.com/falabella-cl/`
- 🇨🇴 **Colombia** — `falabella.com.co/falabella-co/`
- 🇵🇪 **Peru** — `falabella.com.pe/falabella-pe/`

### Supported URL types

```
Category:  https://www.falabella.com/falabella-cl/category/cat720161/Smartphones
Brand:     https://www.falabella.com/falabella-cl/brand/APPLE
Search:    https://www.falabella.com/falabella-cl/search?Ntt=zapatillas
Product:   https://www.falabella.com/falabella-cl/product/17564056/Apple-iPhone-17
```

Colombia example:

```
https://www.falabella.com.co/falabella-co/category/cat1660941/Celulares-y-Telefonos
```

Peru example:

```
https://www.falabella.com.pe/falabella-pe/category/CATG15605/Smartphones
https://www.falabella.com.pe/falabella-pe/search?Ntt=zapatillas
https://www.falabella.com.pe/falabella-pe/brand/APPLE
```

## Example Input

``json
{
"start_urls": [
{
"url": "[https://www.falabella.com/falabella-cl/collection/jackets12?mkid=CP_MC1_CHA_2266](https://www.falabella.com/falabella-cl/collection/jackets12?mkid=CP_MC1_CHA_2266)"
}
"scrape_product_page": true,
"scrape_reviews": true,
"scrape_question_answers": true,
"max_products": 10,
"max_reviews": 10,
"max_question_answers": 10,
]
}

```
## Example Output

Each product item includes:

```json
{
  "productId": "883684478",
  "sku": "883684481",
  "name": "Chaqueta Mujer  Sybilla",
  "brand": "SYBILLA",
  "price": 39990.0,
  "currency": "CLP",
  "country": "CL",
  "imageUrl": "https://media.falabella.com/falabellaCL/883684481_1/public",
  "additionalImages": [
    "https://media.falabella.com/falabellaCL/883684481_2/public",
    "https://media.falabella.com/falabellaCL/883684481_3/public",
    "https://media.falabella.com/falabellaCL/883684481_4/public",
    "https://media.falabella.com/falabellaCL/883684481_5/public"
  ],
  "description": "Chaqueta Mujer  Sybilla",
  "variants": [
    "Negro / XS",
    "Negro / S",
    "Negro / M",
    "Negro / L",
    "Negro / XL",
    "Negro / XXL"
  ],
  "rating": 4.8,
  "reviewCount": 10,
  "reviews": [
    {
      "text": "Hola! Tendré que cambiarlo por talla. Muy grande.",
      "rating": 4,
      "author": "Magnolia",
      "date": "2026-04-20T19:21:37.000+00:00"
    },
    {
      "rating": 5,
      "author": "Pamela",
      "date": "2026-04-20T19:12:15.000+00:00"
    }
  ],
  "availability": "In Stock",
  "breadcrumb": [
    "Abrigos y Chaquetas",
    "Mujer - Moda Mujer"
  ],
  "link": "https://www.falabella.com/falabella-cl/product/883684478/Chaqueta-Mujer--Sybilla"
}
```

## Pricing (Pay-Per-Event)

This Actor uses pay-per-event billing. You are only charged for what you actually scrape.

| Event | Price | When charged |
| --- | --- | --- |
| `product-listing` | $0.002 | Each product discovered from a category/brand/search listing (no page scraping) |
| `product-page` | $0.005 | Each product enriched with full detail from the product page (description, features, specs) |
| `review` | $0.0005 | Per individual customer review fetched |
| `question-answer` | $0.0005 | Per individual Q&A item fetched |