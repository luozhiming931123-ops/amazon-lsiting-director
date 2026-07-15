# Hair Color Intent Taxonomy

## Intent Groups

Use these groups for dye and hair-color Listings:

- `red`
- `brown`
- `blonde`
- `black_dark`
- `gray_coverage`
- `ammonia_free`
- `semi_permanent`
- `no_bleach`
- `root_touchup`
- `natural_herbal_organic`
- `long_lasting`
- `easy_application`
- `damage_repair`
- `professional_salon`
- `color_specific_shade`
- `spanish_latino`

## Default Slot Mapping

| Intent group | Default slot | Requirement |
|---|---|---|
| gray_coverage | Title or Item Highlights | Product must support gray coverage |
| ammonia_free | Title or Item Highlights | Formula must be confirmed ammonia-free |
| semi_permanent | Title or Item Highlights | Product type must match |
| no_bleach | Item Highlights or Bullets | Must be true and not misleading |
| root_touchup | Needs confirmation | Product must fit root touch-up use |
| natural_herbal_organic | Bullets or Item Highlights | Ingredient proof required |
| long_lasting | Bullets or Item Highlights | Claim support needed |
| easy_application | Bullets | Usually conversion support |
| damage_repair | Bullets | Avoid unless product supports repair claim |
| professional_salon | Bullets or Avoid | Risky if not supported |
| color_specific_shade | Title or Item Highlights | Depends on variation structure |
| spanish_latino | Backend or market-specific copy | Avoid default Title use |

## Claim Gate

If evidence is only an ad search term, the intent can be recognized but not promoted into visible Listing claims until product facts support it.

