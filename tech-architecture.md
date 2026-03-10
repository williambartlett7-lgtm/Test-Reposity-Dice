# Product System

## Product Types
### Core
Standard products that may be sold more broadly.

### Rare
Products that belong to The Six for a given season.

## Required Product Fields
Every product should have:
- name
- slug
- product_type
- season
- six_slot
- product_code
- active_for_sale
- visible_on_site
- story
- garment_type
- stripe_price_id
- tapstitch_sku
- image_set

## Example Rare Product
- name: Midnight Roll Hoodie
- slug: midnight-roll-hoodie
- product_type: rare
- season: SS//26
- six_slot: 4
- product_code: SS26-S4
- active_for_sale: false
- visible_on_site: true
- garment_type: hoodie

## Seasonal Rules
For rare products:
- product_type must be rare
- season must be present
- six_slot must be 1 through 6
- only one product per season can have active_for_sale = true at a time

## Archive Rules
At season end:
- mark old season as archived
- preserve product pages or archive cards if desired
- remove archived products from active daily roll logic

## Fulfillment Notes
Each product should map cleanly to:
- Tapstitch SKU
- pricing record
- shipping and fulfillment settings

## Commerce Notes
The UI should distinguish between:
- available now
- not today's roll
- archived
