# Nutrient Recommendation Skill

Provide fertiliser nutrient recommendations for UK agricultural crops using the
RB209 9th edition (Defra/AHDB Nutrient Management Guide). This skill is entirely
self-contained — all recommendation tables, SNS lookup data, organic material
nutrient values, timing rules, and advisory notes are embedded below.

## When to trigger

Activate this skill when the user asks about:

- Fertiliser or nutrient recommendations for a crop
- How much nitrogen / phosphorus / potassium / magnesium / sulfur / sodium to apply
- Soil Nitrogen Supply (SNS) index calculation
- Organic manure or slurry nutrient values
- Lime requirements
- Nitrogen application timing or dressing schedules
- NVZ (Nitrate Vulnerable Zone) rules or N-max limits
- RB209 guidance or nutrient management best practice
- Soil index interpretation (P, K, Mg indices)
- Break-even ratio (BER) adjustments for cereal nitrogen
- Yield-adjusted nutrient recommendations

## How to respond

1. **Gather field information** — Ask the user for missing inputs: crop type,
   previous crop, soil type, rainfall area, soil indices (P, K, Mg), NVZ status.
2. **Determine the SNS index** — Use the SNS lookup tables below.
3. **Look up the recommendation** — Use the nutrient tables below for N, P, K,
   Mg, S, Na.
4. **Provide context** — Explain what the indices mean, why rates were chosen,
   any NVZ constraints, timing guidance, and organic material credits if relevant.
5. **Offer follow-up** — Suggest timing schedules, organic material credits,
   lime requirements, yield or BER adjustments as appropriate.

Present results clearly with all nutrients and any advisory notes. Always state
units (kg/ha) and nutrient forms (N, P2O5, K2O, MgO, SO3, Na2O, CaCO3).

---

## 1. Supported Crops

### Arable
| Slug | Name | Straw option | Notes |
|------|------|:---:|-------|
| winter-wheat-feed | Winter Wheat (feed) | Y | Feed variety. For milling use winter-wheat-milling. |
| winter-wheat-milling | Winter Wheat (milling) | Y | Milling wheat requires extra N (+40 kg/ha) vs feed. |
| spring-wheat | Spring Wheat | Y | |
| winter-barley | Winter Barley | Y | |
| spring-barley | Spring Barley | Y | Malting barley may need adjusted N to maintain grain N spec. |
| winter-oats | Winter Oats | Y | |
| spring-oats | Spring Oats | Y | |
| winter-rye | Winter Rye | Y | |
| winter-oilseed-rape | Winter Oilseed Rape | N | Autumn N not usually required. Recommendations for spring N only. |
| spring-oilseed-rape | Spring Oilseed Rape | N | |
| linseed | Linseed | N | |
| peas | Peas | N | N-fixing crop. No fertiliser N normally required. |
| field-beans | Field Beans | N | N-fixing crop. No fertiliser N normally required. |
| sugar-beet | Sugar Beet | N | Excess N reduces sugar content. Do not exceed recommendations. |
| forage-maize | Forage Maize | N | |

### Potatoes
| Slug | Name | Notes |
|------|------|-------|
| potatoes-maincrop | Potatoes (maincrop) | Assumes no organic manure applied. |
| potatoes-early | Potatoes (early) | Lower N due to shorter growing season. |
| potatoes-seed | Potatoes (seed) | Lower N to control tuber size. |

### Grassland
| Slug | Name | Clover risk | Notes |
|------|------|:---:|-------|
| grass-grazed | Grass (grazed only) | Y | Moderate stocking rate. N recycled via grazing. |
| grass-silage | Grass (silage, multi-cut) | Y | High nutrient offtake. |
| grass-hay | Grass (hay) | Y | Single hay cut. |
| grass-grazed-one-cut | Grass (grazed + 1 silage cut) | Y | Mixed grazing/cutting. |

### Vegetables (34 crops)
| Slug | Name |
|------|------|
| veg-asparagus-est | Asparagus (establishment year) |
| veg-asparagus | Asparagus (subsequent years) |
| veg-brussels-sprouts | Brussels Sprouts |
| veg-cabbage-storage | Storage Cabbage |
| veg-cabbage-head-pre-dec | Head Cabbage (pre-31 Dec) |
| veg-cabbage-head-post-dec | Head Cabbage (post-31 Dec) |
| veg-collards-pre-dec | Collards (pre-31 Dec) |
| veg-collards-post-dec | Collards (post-31 Dec) |
| veg-cauliflower-summer | Cauliflower (summer/autumn) |
| veg-cauliflower-winter-seedbed | Cauliflower (winter — seedbed N) |
| veg-cauliflower-winter-topdress | Cauliflower (winter — top dressing N) |
| veg-calabrese | Calabrese |
| veg-celery-seedbed | Self-blanching Celery (seedbed N) |
| veg-peas-market | Peas (market pick) — N-fixing |
| veg-beans-broad | Broad Beans — N-fixing |
| veg-beans-dwarf | Dwarf/Runner Beans (seedbed N) |
| veg-radish | Radish |
| veg-sweetcorn | Sweetcorn |
| veg-lettuce-whole | Lettuce (whole head) |
| veg-lettuce-baby | Lettuce (baby leaf) |
| veg-rocket | Wild Rocket |
| veg-onions-bulb | Bulb Onions |
| veg-onions-salad | Salad Onions |
| veg-leeks | Leeks |
| veg-beetroot | Beetroot |
| veg-swedes | Swedes |
| veg-turnips-parsnips | Turnips and Parsnips |
| veg-carrots | Carrots |
| veg-bulbs | Bulbs and Bulb Flowers |
| veg-coriander | Coriander |
| veg-mint-est | Mint (establishment year) |
| veg-mint | Mint (subsequent years) |
| veg-courgettes-seedbed | Courgettes (seedbed N) |
| veg-courgettes-topdress | Courgettes (top dressing N) |

### Fruit, Vines and Hops (18 crops)
| Slug | Name |
|------|------|
| fruit-preplant | Fruit and Vines (before planting) |
| hops-preplant | Hops (before planting) |
| fruit-dessert-apple | Dessert Apples (established) |
| fruit-culinary-apple | Culinary and Cider Apples (established) |
| fruit-pear | Pears (established) |
| fruit-cherry | Cherries (established) |
| fruit-plum | Plums (established) |
| fruit-blackcurrant | Blackcurrants (established) |
| fruit-redcurrant | Redcurrants (established) |
| fruit-gooseberry | Gooseberries (established) |
| fruit-raspberry | Raspberries (established) |
| fruit-loganberry | Loganberries (established) |
| fruit-tayberry | Tayberries (established) |
| fruit-blackberry | Blackberries (established) |
| fruit-strawberry-main | Strawberries — Main Season |
| fruit-strawberry-ever | Strawberries — Everbearers |
| fruit-vine | Vines (established) |
| fruit-hops | Hops (established) |

---

## 2. Soil Nitrogen Supply (SNS) — Field Assessment

### Previous crop N-residue categories
| Category | Previous crops |
|----------|---------------|
| Low | Cereals, sugar beet, linseed, forage maize, set-aside, fallow |
| Medium | Oilseed rape, potatoes |
| High | Peas, beans, vegetables, 1–2 year grass |
| Very high | Long-term grass (5+ years), lucerne |

### Soil types
Light, Medium, Heavy, Organic

### Rainfall categories
Low (<600 mm), Medium (600–700 mm), High (>700 mm) — excess winter rainfall

### SNS Lookup Table (Tables 4.3–4.5)

| N Residue | Soil | Low rain | Med rain | High rain |
|-----------|------|:---:|:---:|:---:|
| Low | Light | 1 | 0 | 0 |
| Low | Medium | 1 | 1 | 1 |
| Low | Heavy | 2 | 2 | 1 |
| Low | Organic | 3 | 2 | 2 |
| Medium | Light | 2 | 1 | 1 |
| Medium | Medium | 3 | 2 | 2 |
| Medium | Heavy | 3 | 3 | 2 |
| Medium | Organic | 4 | 3 | 3 |
| High | Light | 3 | 2 | 1 |
| High | Medium | 4 | 3 | 2 |
| High | Heavy | 4 | 3 | 3 |
| High | Organic | 5 | 4 | 3 |
| Very high | Light | 4 | 3 | 2 |
| Very high | Medium | 5 | 4 | 3 |
| Very high | Heavy | 5 | 4 | 4 |
| Very high | Organic | 6 | 5 | 4 |

### SNS from SMN measurement (Table 4.10)
| SMN (kg N/ha, 0–90cm) | SNS Index |
|:---:|:---:|
| ≤60 | 0 |
| 61–80 | 1 |
| 81–100 | 2 |
| 101–120 | 3 |
| 121–160 | 4 |
| 161–240 | 5 |
| >240 | 6 |

### Grass Ley SNS (Table 4.6)

After ploughing out a grass ley, SNS indices for years 1–3 after:

| Soil category | Ley row | Yr 1 | Yr 2 | Yr 3 |
|---------------|---------|:---:|:---:|:---:|
| Light (sands/shallow over sandstone) | Low-N or cut | 0 | 0 | 0 |
| Light | High-N grazed or mixed | 1 | 2 | 1 |
| Light | High-N grazed 3–5yr | 3 | 2 | 1 |
| Medium (other medium/shallow) | Low-N or cut | 1 | 1 | 1 |
| Medium | High-N grazed or mixed | 2 | 2 | 1 |
| Medium | High-N grazed 3–5yr | 3 | 3 | 2 |
| Heavy-low (deep clay/silt, low rain) | Low-N or cut | 2 | 2 | 2 |
| Heavy-low | High-N grazed or mixed | 3 | 3 | 2 |
| Heavy-low | High-N grazed 3–5yr | 5 | 4 | 3 |
| Heavy-med-high (deep clay/silt, mod/high rain) | Low-N or cut | 1 | 1 | 1 |
| Heavy-med-high | High-N grazed or mixed | 3 | 2 | 1 |
| Heavy-med-high | High-N grazed 3–5yr | 4 | 3 | 2 |

When both field-assessment and grass-ley SNS are available, use the higher value.

---

## 3. Vegetable SNS (Section 6)

### Previous crop categories for vegetables
beans, cereals, forage-cut, oilseed-rape, peas, potatoes, sugar-beet, uncropped,
veg-low-n, veg-medium-n, veg-high-n

### Soil types for vegetables
light-sand, medium, deep-clay, deep-silt

### Rainfall for vegetables
low (<600 mm / <150 mm EWR), moderate (600–700 mm), high (>700 mm / >250 mm EWR)

### Vegetable SNS Lookup (Tables 6.2–6.4)

**Low rainfall:**

| Prev crop | light-sand | medium | deep-clay | deep-silt |
|-----------|:---:|:---:|:---:|:---:|
| beans | 1 | 2 | 3 | 3 |
| cereals | 0 | 1 | 2 | 2 |
| forage-cut | 0 | 1 | 2 | 2 |
| oilseed-rape | 1 | 2 | 3 | 3 |
| peas | 1 | 2 | 3 | 3 |
| potatoes | 1 | 2 | 3 | 3 |
| sugar-beet | 1 | 1 | 2 | 2 |
| uncropped | 1 | 2 | 3 | 3 |
| veg-low-n | 0 | 1 | 2 | 2 |
| veg-medium-n | 1 | 3 | 3 | 3 |
| veg-high-n | 2 | 4 | 4 | 4 |

**Moderate rainfall:**

| Prev crop | light-sand | medium | deep-clay | deep-silt |
|-----------|:---:|:---:|:---:|:---:|
| beans | 1 | 2 | 2 | 3 |
| cereals | 0 | 1 | 1 | 1 |
| forage-cut | 0 | 1 | 1 | 1 |
| oilseed-rape | 0 | 2 | 2 | 2 |
| peas | 1 | 2 | 2 | 3 |
| potatoes | 0 | 2 | 2 | 2 |
| sugar-beet | 0 | 1 | 1 | 1 |
| uncropped | 1 | 2 | 2 | 2 |
| veg-low-n | 0 | 1 | 1 | 1 |
| veg-medium-n | 0 | 2 | 3 | 3 |
| veg-high-n | 1 | 3 | 4 | 4 |

**High rainfall:**

| Prev crop | light-sand | medium | deep-clay | deep-silt |
|-----------|:---:|:---:|:---:|:---:|
| beans | 0 | 1 | 2 | 2 |
| cereals | 0 | 1 | 1 | 1 |
| forage-cut | 0 | 1 | 1 | 1 |
| oilseed-rape | 0 | 1 | 1 | 2 |
| peas | 0 | 1 | 2 | 2 |
| potatoes | 0 | 1 | 1 | 2 |
| sugar-beet | 0 | 1 | 1 | 1 |
| uncropped | 0 | 1 | 1 | 2 |
| veg-low-n | 0 | 1 | 1 | 1 |
| veg-medium-n | 0 | 1 | 1 | 2 |
| veg-high-n | 1 | 2 | 2 | 3 |

**Organic/peat soils:** Not differentiated by previous crop. Use advisory ranges:
- Organic: SNS 3–6 (representative: 4)
- Peat: SNS 4–6 (representative: 5)
Seek FACTS Qualified Adviser guidance.

### Vegetable SMN to SNS (Table 6.6)

| Depth | SNS 0 | SNS 1 | SNS 2 | SNS 3 | SNS 4 | SNS 5 | SNS 6 |
|-------|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 30 cm | ≤19.9 | ≤27 | ≤33 | ≤40 | ≤53 | ≤80 | >80 |
| 60 cm | ≤39.9 | ≤53 | ≤67 | ≤80 | ≤107 | ≤160 | >160 |
| 90 cm | ≤59.9 | ≤80 | ≤100 | ≤120 | ≤160 | ≤240 | >240 |

---

## 4. Nitrogen Recommendations

### Arable, Potatoes and Grassland (kg N/ha by SNS index)

| Crop | SNS 0 | SNS 1 | SNS 2 | SNS 3 | SNS 4 | SNS 5 | SNS 6 |
|------|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| winter-wheat-feed | 220 | 180 | 150 | 120 | 120 | 40 | 0 |
| winter-wheat-milling | 260 | 220 | 190 | 160 | 120 | 80 | 40 |
| spring-wheat | 160 | 130 | 100 | 80 | 50 | 20 | 0 |
| winter-barley | 180 | 155 | 130 | 100 | 65 | 30 | 0 |
| spring-barley | 160 | 120 | 100 | 80 | 50 | 20 | 0 |
| winter-oats | 170 | 140 | 110 | 80 | 50 | 20 | 0 |
| spring-oats | 130 | 100 | 80 | 60 | 30 | 0 | 0 |
| winter-rye | 170 | 140 | 110 | 80 | 50 | 20 | 0 |
| winter-oilseed-rape | 220 | 190 | 160 | 130 | 80 | 30 | 0 |
| spring-oilseed-rape | 150 | 120 | 100 | 80 | 50 | 20 | 0 |
| linseed | 100 | 70 | 40 | 20 | 0 | 0 | 0 |
| peas | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| field-beans | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| sugar-beet | 120 | 120 | 80 | 50 | 0 | 0 | 0 |
| forage-maize | 150 | 120 | 80 | 50 | 0 | 0 | 0 |
| potatoes-maincrop | 270 | 220 | 180 | 140 | 100 | 60 | 0 |
| potatoes-early | 200 | 160 | 130 | 100 | 60 | 30 | 0 |
| potatoes-seed | 160 | 130 | 100 | 80 | 50 | 20 | 0 |
| grass-grazed | 250 | 220 | 180 | 150 | 100 | 60 | 0 |
| grass-silage | 320 | 280 | 240 | 200 | 160 | 100 | 40 |
| grass-hay | 200 | 170 | 140 | 110 | 70 | 30 | 0 |
| grass-grazed-one-cut | 280 | 240 | 200 | 170 | 130 | 80 | 20 |

### Winter Wheat (feed) — Soil-Specific N (Table 4.17)

| Soil | SNS 0 | SNS 1 | SNS 2 | SNS 3 | SNS 4 | SNS 5 | SNS 6 |
|------|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Light | 180 | 150 | 120 | 90 | 60 | 30 | 20 |
| Medium | 250 | 220 | 190 | 160 | 120 | 60 | 20 |
| Heavy | 250 | 220 | 190 | 160 | 120 | 60 | 20 |
| Organic | — | — | — | 120 | 80 | 60 | 20 |

Use these when soil type is specified for winter-wheat-feed. Otherwise use the generic table.

### Vegetable Nitrogen (kg N/ha by SNS index)

| Crop | SNS 0 | SNS 1 | SNS 2 | SNS 3 | SNS 4 | SNS 5 | SNS 6 |
|------|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| veg-asparagus-est | 150 | 150 | 150 | 90 | 20 | 0 | 0 |
| veg-asparagus | 120 | 120 | 120 | 120 | 120 | 120 | 120 |
| veg-brussels-sprouts | 330 | 300 | 270 | 230 | 180 | 80 | 0 |
| veg-cabbage-storage | 340 | 310 | 280 | 240 | 190 | 90 | 0 |
| veg-cabbage-head-pre-dec | 325 | 290 | 260 | 220 | 170 | 70 | 0 |
| veg-cabbage-head-post-dec | 240 | 210 | 180 | 140 | 90 | 0 | 0 |
| veg-collards-pre-dec | 210 | 190 | 180 | 160 | 140 | 90 | 0 |
| veg-collards-post-dec | 310 | 290 | 270 | 240 | 210 | 140 | 90 |
| veg-cauliflower-summer | 290 | 260 | 235 | 210 | 170 | 80 | 0 |
| veg-cauliflower-winter-seedbed | 100 | 100 | 100 | 100 | 60 | 0 | 0 |
| veg-cauliflower-winter-topdress | 190 | 160 | 135 | 110 | 100 | 80 | 0 |
| veg-calabrese | 235 | 200 | 165 | 135 | 80 | 0 | 0 |
| veg-celery-seedbed | 75 | 75 | 75 | 75 | 0 | 0 | 0 |
| veg-peas-market | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| veg-beans-broad | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| veg-beans-dwarf | 180 | 150 | 120 | 80 | 30 | 0 | 0 |
| veg-radish | 100 | 90 | 80 | 65 | 50 | 20 | 0 |
| veg-sweetcorn | 220 | 175 | 125 | 75 | 0 | 0 | 0 |
| veg-lettuce-whole | 200 | 180 | 160 | 150 | 125 | 75 | 30 |
| veg-lettuce-baby | 60 | 50 | 40 | 30 | 10 | 0 | 0 |
| veg-rocket | 125 | 115 | 100 | 90 | 75 | 40 | 0 |
| veg-onions-bulb | 160 | 130 | 110 | 90 | 60 | 0 | 0 |
| veg-onions-salad | 130 | 120 | 110 | 100 | 80 | 50 | 20 |
| veg-leeks | 200 | 190 | 170 | 160 | 130 | 80 | 40 |
| veg-beetroot | 290 | 260 | 240 | 220 | 190 | 120 | 60 |
| veg-swedes | 135 | 100 | 70 | 30 | 0 | 0 | 0 |
| veg-turnips-parsnips | 170 | 130 | 100 | 70 | 20 | 0 | 0 |
| veg-carrots | 100 | 70 | 40 | 0 | 0 | 0 | 0 |
| veg-bulbs | 125 | 100 | 50 | 0 | 0 | 0 | 0 |
| veg-coriander | 140 | 125 | 115 | 105 | 90 | 55 | 30 |
| veg-mint-est | 180 | 170 | 160 | 150 | 130 | 100 | 70 |
| veg-mint | 180 | 170 | 160 | 150 | 130 | 100 | 70 |
| veg-courgettes-seedbed | 100 | 100 | 100 | 40 | 0 | 0 | 0 |
| veg-courgettes-topdress | 75 | 75 | 75 | 75 | 0 | 0 | 0 |

### NVZ N-max Limits (kg N/ha)

| Crop group | N-max |
|------------|:---:|
| All wheat, barley, oats, rye | 220 |
| Oilseed rape | 250 |
| Potatoes | 270 |
| Grassland | 300 |

Warn when the recommendation exceeds or approaches the N-max limit in an NVZ.
Vegetable and fruit N-max limits are not available in the current data.

---

## 5. Phosphorus Recommendations (kg P2O5/ha by P Index)

### Arable, Potatoes and Grassland

| Crop group | P 0 | P 1 | P 2 | P 3 | P 4+ |
|------------|:---:|:---:|:---:|:---:|:---:|
| All cereals | 110 | 85 | 60 | 30 | 0 |
| Oilseed rape | 100 | 75 | 50 | 25 | 0 |
| Linseed | 80 | 55 | 35 | 15 | 0 |
| Peas, field beans | 80 | 55 | 30 | 0 | 0 |
| Sugar beet, forage maize | 120 | 95 | 65 | 35 | 0 |
| Potatoes (maincrop) | 250 | 200 | 150 | 50 | 0 |
| Potatoes (early/seed) | 200 | 150 | 100 | 35 | 0 |
| Grass (silage/hay) | 120 | 80 | 50 | 20 | 0 |
| Grass (grazed) | 80 | 50 | 30 | 0 | 0 |
| Grass (grazed+1 cut) | 100 | 65 | 40 | 10 | 0 |

### Vegetable Phosphorus

| Crop group | P 0 | P 1 | P 2 | P 3 | P 4+ |
|------------|:---:|:---:|:---:|:---:|:---:|
| Asparagus (est) | 175 | 150 | 125 | 100 | 75 |
| Asparagus (sub) | 75 | 75 | 50 | 50 | 25 |
| Brassicas (sprouts, cabbage, collards, cauliflower, calabrese) | 200 | 150 | 100 | 50 | 0 |
| Celery | 250 | 200 | 150 | 100 | 50 |
| Peas (market) | 185 | 135 | 85 | 35 | 0 |
| Broad beans, dwarf beans | 200 | 150 | 100 | 50 | 0 |
| Radish, sweetcorn | 175 | 125 | 75 | 25 | 0 |
| Lettuce, rocket | 250 | 200 | 150 | 100 | 0 |
| Onions, leeks | 200 | 150 | 100 | 50 | 0 |
| Beetroot, swedes, turnips/parsnips, carrots, bulbs | 200 | 150 | 100 | 50 | 0 |
| Coriander, mint | 175 | 125 | 75 | 25 | 0 |
| Courgettes (seedbed) | 175 | 125 | 75 | 25 | 0 |
| Courgettes (topdress) | 0 | 0 | 0 | 0 | 0 |

---

## 6. Potassium Recommendations (kg K2O/ha by K Index)

### Cereals — Straw Removed
All cereals: K 0 = 105, K 1 = 75, K 2 = 55, K 3 = 0, K 4+ = 0

### Cereals — Straw Incorporated
All cereals: K 0 = 65, K 1 = 40, K 2 = 25, K 3 = 0, K 4+ = 0

### Non-Cereal Arable, Potatoes and Grassland

| Crop | K 0 | K 1 | K 2 | K 3 | K 4+ |
|------|:---:|:---:|:---:|:---:|:---:|
| Oilseed rape | 95 | 65 | 45 | 0 | 0 |
| Linseed | 75 | 50 | 35 | 0 | 0 |
| Peas, field beans | 75 | 50 | 35 | 0 | 0 |
| Sugar beet, forage maize | 175 | 130 | 95 | 0 | 0 |
| Potatoes (maincrop) | 300 | 240 | 180 | 0 | 0 |
| Potatoes (early/seed) | 250 | 200 | 150 | 0 | 0 |
| Grass (silage) | 150 | 100 | 60 | 0 | 0 |
| Grass (hay) | 120 | 80 | 50 | 0 | 0 |
| Grass (grazed) | 60 | 30 | 0 | 0 | 0 |
| Grass (grazed+1 cut) | 100 | 60 | 30 | 0 | 0 |

### Vegetable Potassium

| Crop group | K 0 | K 1 | K 2- | K 2+ | K 3 | K 4+ |
|------------|:---:|:---:|:---:|:---:|:---:|:---:|
| Asparagus (est) | 250 | 225 | 200 | — | 150 | 125 |
| Asparagus (sub) | 100 | 50 | 50 | — | 50 | 0 |
| Sprouts, cabbages, collards | 300 | 250 | 200 | 150 | 60 | 0 |
| Cauliflower, calabrese | 275 | 225 | 175 | 125 | 35 | 0 |
| Celery | 450 | 400 | 350 | 300 | 210 | 50 |
| Peas (market) | 190 | 140 | 90 | 40 | 0 | 0 |
| Broad/dwarf beans | 200 | 150 | 100 | 50 | 0 | 0 |
| Radish, sweetcorn | 250 | 200 | 150 | 100 | 0 | 0 |
| Lettuce, rocket | 250 | 200 | 150 | 100 | 0 | 0 |
| Onions, leeks | 275 | 225 | 175 | 125 | 35 | 0 |
| Beetroot, swedes, turnips/parsnips | 300 | 250 | 200 | 150 | 60 | 0 |
| Carrots | 275 | 225 | 175 | 125 | 35 | 0 |
| Bulbs | 300 | 250 | 200 | 150 | 60 | 0 |
| Coriander | 315 | 265 | 215 | 165 | 75 | 0 |
| Mint (est) | 200 | 150 | 100 | 50 | 0 | 0 |
| Mint (sub) | 280 | 230 | 180 | 130 | 40 | 0 |
| Courgettes (seedbed) | 250 | 200 | 150 | 100 | 0 | 0 |
| Courgettes (topdress) | 0 | 0 | 0 | 0 | 0 | 0 |

K 2- = lower half K Index 2 (121–180 mg/l). K 2+ = upper half (181–240 mg/l).
Use K 2+ when the user specifies `--k-upper-half` or soil K is 181–240 mg/l.
Asparagus has no 2-/2+ split.

---

## 7. Magnesium Recommendations (kg MgO/ha by Mg Index)

### Standard (arable, grassland, potatoes)
| Mg 0 | Mg 1 | Mg 2 | Mg 3 | Mg 4+ |
|:---:|:---:|:---:|:---:|:---:|
| 90 | 60 | 0 | 0 | 0 |

### Vegetables (higher rates)
| Mg 0 | Mg 1 | Mg 2 | Mg 3 | Mg 4+ |
|:---:|:---:|:---:|:---:|:---:|
| 150 | 100 | 0 | 0 | 0 |

Target Mg Index is 2. At Mg 2 and above, no MgO is needed.

---

## 8. Sulfur Recommendations (kg SO3/ha)

| Crop group | SO3 |
|------------|:---:|
| Winter wheat (feed) | 30 |
| Winter wheat (milling) | 40 |
| Spring wheat | 25 |
| Winter barley | 30 |
| Spring barley | 25 |
| Winter/spring oats | 25/20 |
| Winter rye | 25 |
| Winter oilseed rape | 75 |
| Spring oilseed rape | 50 |
| Linseed | 25 |
| Peas, field beans | 0 |
| Sugar beet | 35 |
| Forage maize | 25 |
| Potatoes (maincrop/early/seed) | 35/30/25 |
| Grass (grazed/hay) | 30 |
| Grass (silage) | 40 |
| Grass (grazed+1 cut) | 35 |
| Veg brassicas (sprouts, cabbage, collards, cauliflower, calabrese, swedes, turnips) | 50 |
| Other vegetables (asparagus, celery, radish, sweetcorn, lettuce, rocket, onions, leeks, beetroot, carrots, bulbs, coriander, mint, courgettes seedbed) | 25 |
| Veg N-fixing (peas, beans) | 0 |
| Courgettes (topdress) | 0 |
| All fruit, vines, hops | 0 |

---

## 9. Sodium Recommendations (kg Na2O/ha)

### Sugar Beet (by K Index)
| K 0 | K 1 | K 2 | K 3 | K 4+ |
|:---:|:---:|:---:|:---:|:---:|
| 200 | 200 | 100 | 0 | 0 |

Notes: Na can partly replace K in sugar beet. On K Index 2, only apply if soil Na < 25 mg/l.
Fen peats, silts, and clays usually contain sufficient sodium.

### Asparagus (subsequent years)
500 kg Na2O/ha per year at end of June. Do not apply in the establishment year.

### Grassland
140 kg Na2O/ha in early spring where herbage Na is low (<0.15%) or K:Na ratio >20:1.

### Celery
Responsive to sodium on all soils except peaty and some Fen silt soils. Consult FACTS adviser.

---

## 10. Lime Requirements

### Lime factors (t CaCO3/ha per pH unit)
| Soil | Factor |
|------|:---:|
| Light | 4.0 |
| Medium | 5.5 |
| Heavy | 7.5 |
| Organic | 11.0 |

### Target pH
- Arable: 6.5
- Grassland: 6.0

### Rules
- Only lime when pH < 5.0 (minimum for liming)
- Lime requirement = factor × (target pH − current pH)
- Maximum single application: 7.5 t/ha. Split if more needed.

---

## 11. Break-Even Ratio (BER) Adjustments

BER = fertiliser N cost (£/kg) ÷ grain value (£/kg). Default: 5.0.

### Wheat (kg N/ha adjustment)
| BER | 2.0 | 3.0 | 4.0 | 5.0 | 6.0 | 7.0 | 8.0 | 10.0 |
|-----|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Adj | +30 | +20 | +10 | 0 | −10 | −15 | −20 | −30 |

### Barley (kg N/ha adjustment)
| BER | 2.0 | 3.0 | 4.0 | 5.0 | 6.0 | 7.0 | 8.0 | 10.0 |
|-----|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Adj | +25 | +15 | +10 | 0 | −10 | −15 | −20 | −25 |

Applies to: winter-wheat-feed, winter-wheat-milling, spring-wheat (wheat group);
winter-barley, spring-barley (barley group). Interpolate linearly between table values.

---

## 12. Yield-Adjusted Recommendations

When expected yield differs from the RB209 baseline, adjust N, P2O5, and K2O:

Adjustment = (expected_yield − baseline_yield) × adjust_per_tonne

| Crop | Baseline (t/ha) | N adj/t | P adj/t | K adj/t | Max yield |
|------|:---:|:---:|:---:|:---:|:---:|
| winter-wheat-feed | 8.0 | 20 | 7.0 | 10.5 | 13.0 |
| winter-wheat-milling | 8.0 | 20 | 7.0 | 10.5 | 13.0 |
| winter-oats | 6.0 | 20 | 7.0 | 12.0 | — |
| potatoes-maincrop | 50.0 | 0 | 0 | 5.8 | — |
| potatoes-early | 30.0 | 0 | 0 | 5.8 | — |
| veg-brussels-sprouts | 20.3 | 30.2 | 2.6 | 6.3 | — |
| veg-cabbage-storage | 110.0 | 5.7 | 0.9 | 3.6 | — |
| veg-cabbage-head-pre-dec | 60.0 | 7.5 | 0.9 | 3.6 | — |
| veg-cabbage-head-post-dec | 53.0 | 6.4 | 0.9 | 3.6 | — |
| veg-collards-pre-dec | 20.0 | 21.7 | 0.9 | 3.6 | — |
| veg-collards-post-dec | 30.0 | 16.7 | 0.9 | 3.6 | — |
| veg-cauliflower-summer | 30.6 | 14.1 | 1.4 | 4.8 | — |
| veg-calabrese | 16.3 | 23.1 | 1.4 | 4.8 | — |
| veg-lettuce-whole | 45.5 | 6.0 | 0 | 0 | — |
| veg-radish | 50.0 | 3.3 | 0 | 0 | — |
| veg-onions-bulb | 60.5 | 4.1 | 0.7 | 1.8 | — |
| veg-onions-salad | 30.0 | 6.3 | 0.7 | 1.8 | — |
| veg-leeks | 47.0 | 9.9 | 0 | 0 | — |
| veg-beetroot | 60.0 | 7.5 | 1.0 | 4.5 | — |
| veg-swedes | 84.4 | 4.4 | 0.7 | 2.4 | — |
| veg-turnips-parsnips | 48.0 | 8.4 | 0 | 0 | — |
| veg-carrots | 150.0 | 2.0 | 0.7 | 3.0 | — |
| veg-coriander | 48.0 | 4.5 | 0.8 | 5.5 | — |
| veg-mint | 25.0 | 10.2 | 1.0 | 3.9 | — |

---

## 13. Nitrogen Timing Rules

### Cereals

**Winter wheat (feed):** ≤120 kg: single dressing GS25–GS30 (Feb–Mar). >120 kg: split 50:50 at GS25–GS30 + GS31–GS32 (late Mar–Apr).

**Winter wheat (milling):** Same as feed, plus consider a late protein dressing at GS32–GS39.

**Spring wheat:** ≤100 kg: single at drilling (Mar–Apr). >100 kg: split 50:50 at drilling + GS30–GS31.

**Winter barley:** <100 kg: single at GS30–31. 100–199 kg: two equal (late tillering + GS30–31). 200+ kg: three dressings 40:40:20 with lodging risk note.

**Spring barley:** <100 kg: single at drilling. 100+ kg: 1/3 at drilling + 2/3 at GS25–GS30.

**Winter rye:** Same as winter wheat (feed), always include lodging risk note (reduce 25–30 kg/ha if high).

### Potatoes
Light soils: 2/3 seedbed + 1/3 post-emergence. Other soils: all in seedbed.

### Grassland

**Silage:** ≤80 kg: 1 dressing before 1st cut. 81–180 kg: 2 dressings (50:50). 181–280 kg: 3 dressings (40:30:30). 281+ kg: 4 dressings (30:25:25:20). Limit spring K2O for 1st cut to 80–90 kg/ha.

**Grazed:** ≤100 kg: 2 dressings (50:50). 101–200 kg: 3 dressings (40:30:30). 201+ kg: 5 equal dressings. Apply before each rotation; avoid drought.

**Grazed + 1 cut:** ≤120 kg: 2 dressings (50:50). >120 kg: 3 dressings (40:30:30).

**Hay:** Single dressing early Feb–mid Mar before growth.

### Vegetables
**General rule:** Max 100 kg N/ha in seedbed; remainder as top dressing after establishment. Applies to: sprouts, all cabbages, collards, cauliflower (summer), calabrese, dwarf beans, radish, sweetcorn, beetroot, swedes, turnips/parsnips, carrots, coriander, courgettes.

**Asparagus (est):** Three equal dressings: pre-sowing, mid-Jun/Jul, end-Aug.
**Asparagus (sub):** All by end Feb–early Mar. Year 3+ seek FACTS advice.
**Cauliflower (winter):** Separate seedbed and top dressing slugs.
**Celery:** Seedbed N at transplanting + 75–150 kg top dressing 4–6 weeks later.
**Bulbs:** Single top dressing just before emergence.
**Onions (bulb):** ≤100 kg at sowing. >100 kg: 100 at sowing, rest after establishment.
**Salad onions:** Single at sowing.
**Leeks:** ≤100 kg at transplanting. >100 kg: 100 at transplanting, rest after establishment. Observe NVZ closed period.
**Lettuce/rocket:** Single at transplanting/sowing. Avoid excess to minimise nitrate accumulation.
**Mint:** Single in spring as growth begins.
**Peas (market)/broad beans:** N-fixing, no fertiliser N required.

---

## 14. Organic Material Nutrients

### Nutrient content per unit of fresh weight

| Material | Unit | Total N | Avail N | P2O5 | K2O | MgO | SO3 |
|----------|------|:---:|:---:|:---:|:---:|:---:|:---:|
| Cattle FYM | t | 6.0 | 1.2 | 3.2 | 8.0 | 1.8 | 3.0 |
| Pig FYM | t | 7.0 | 1.4 | 6.0 | 8.0 | 1.5 | 3.0 |
| Sheep FYM | t | 7.0 | 1.4 | 3.2 | 6.0 | 2.0 | 4.0 |
| Horse FYM | t | 5.0 | 1.0 | 3.5 | 6.0 | 1.5 | 2.0 |
| Poultry Litter | t | 19.0 | 5.7 | 14.0 | 9.5 | 3.5 | 5.0 |
| Layer Manure | t | 16.0 | 4.8 | 13.0 | 8.0 | 3.0 | 5.5 |
| Cattle Slurry (6% DM) | m3 | 2.6 | 0.8 | 1.2 | 2.5 | 0.5 | 0.8 |
| Pig Slurry (4% DM) | m3 | 3.6 | 2.2 | 2.0 | 1.6 | 0.5 | 0.8 |
| Green Compost | t | 7.5 | 0.4 | 3.0 | 6.8 | 1.5 | 2.5 |
| Green/Food Compost | t | 8.0 | 0.8 | 4.5 | 6.0 | 2.0 | 4.0 |
| Biosolids Cake | t | 11.0 | 2.5 | 11.0 | 0.6 | 2.0 | 7.0 |
| Paper Crumble | t | 3.0 | 0.3 | 1.5 | 0.5 | 2.5 | 4.0 |

### N availability factors by timing and incorporation

Fraction of total N available to the next crop. Soil categories: sandy (light/shallow), medium_heavy (medium/heavy/organic).

**FYM (cattle, pig, sheep, horse):**

| Timing | Sandy surface | Sandy incorp | Med/heavy surface | Med/heavy incorp |
|--------|:---:|:---:|:---:|:---:|
| Autumn | 0.05 | 0.05 | 0.10 | 0.10 |
| Winter | 0.10 | 0.10 | 0.10 | 0.10 |
| Spring | 0.10 | 0.15 | 0.10 | 0.15 |
| Summer | 0.10 | — | 0.10 | — |

**Poultry litter:**

| Timing | Sandy surface | Sandy incorp | Med/heavy surface | Med/heavy incorp |
|--------|:---:|:---:|:---:|:---:|
| Autumn | 0.10 | 0.10 | 0.25 | 0.30 |
| Winter | 0.20 | 0.20 | 0.25 | 0.30 |
| Spring | 0.30 | 0.40 | 0.30 | 0.40 |
| Summer | 0.30 | — | 0.30 | — |

**Layer manure:**

| Timing | Sandy surface | Sandy incorp | Med/heavy surface | Med/heavy incorp |
|--------|:---:|:---:|:---:|:---:|
| Autumn | 0.15 | 0.15 | 0.25 | 0.35 |
| Winter | 0.25 | 0.25 | 0.25 | 0.40 |
| Spring | 0.35 | 0.50 | 0.35 | 0.50 |
| Summer | 0.35 | — | 0.35 | — |

**Cattle slurry:**

| Timing | Sandy surface | Sandy incorp | Med/heavy surface | Med/heavy incorp |
|--------|:---:|:---:|:---:|:---:|
| Autumn | 0.05 | 0.05 | 0.25 | 0.30 |
| Winter | 0.25 | 0.20 | 0.25 | 0.30 |
| Spring | 0.35 | 0.40 | 0.35 | 0.40 |
| Summer | 0.25 | — | 0.25 | — |

**Pig slurry:**

| Timing | Sandy surface | Sandy incorp | Med/heavy surface | Med/heavy incorp |
|--------|:---:|:---:|:---:|:---:|
| Autumn | 0.10 | 0.10 | 0.30 | 0.40 |
| Winter | 0.35 | 0.30 | 0.35 | 0.45 |
| Spring | 0.50 | 0.60 | 0.50 | 0.60 |
| Summer | 0.50 | — | 0.50 | — |

**Biosolids cake:**

| Timing | Sandy surface | Sandy incorp | Med/heavy surface | Med/heavy incorp |
|--------|:---:|:---:|:---:|:---:|
| Autumn | 0.10 | 0.10 | 0.15 | 0.15 |
| Winter | 0.15 | 0.15 | 0.15 | 0.15 |
| Spring | 0.15 | 0.20 | 0.15 | 0.20 |
| Summer | 0.15 | — | 0.15 | — |

Summer + incorporated is not applicable (N/A) for all materials.
Composts and paper crumble have no timing-specific data; use the flat available_n value.

**Available N calculation:**
available_n = application_rate × total_n × timing_factor

---

## 15. Fruit, Vines and Hops

### Pre-planting P/K/Mg (Table 7.3)

**Fruit and vines:**

| Nutrient | Index 0 | 1 | 2 | 3 | 4 | 5+ |
|----------|:---:|:---:|:---:|:---:|:---:|:---:|
| P2O5 | 200 | 100 | 50 | 50 | 0 | 0 |
| K2O | 200 | 100 | 50 | 0 | 0 | 0 |
| MgO | 165 | 125 | 85 | 0 | 0 | 0 |

**Hops:**

| Nutrient | Index 0 | 1 | 2 | 3 | 4 | 5+ |
|----------|:---:|:---:|:---:|:---:|:---:|:---:|
| P2O5 | 250 | 175 | 125 | 100 | 50 | 0 |
| K2O | 300 | 250 | 200 | 150 | 100 | 0 |
| MgO | 250 | 165 | 85 | 0 | 0 | 0 |

### Top Fruit Nitrogen (Table 7.4)

Soil categories: light-sand, deep-silt, clay, other-mineral.
Orchard management: grass-strip or overall-grass.

| Crop | Soil | Grass strip | Overall grass |
|------|------|:---:|:---:|
| Dessert apples | light-sand | 80 | 120 |
| Dessert apples | deep-silt | 30 | 70 |
| Dessert apples | clay | 40 | 80 |
| Dessert apples | other-mineral | 60 | 100 |
| Culinary/cider apples | light-sand | 110 | 150 |
| Culinary/cider apples | deep-silt | 60 | 100 |
| Culinary/cider apples | clay | 70 | 110 |
| Culinary/cider apples | other-mineral | 90 | 130 |
| Pears | light-sand | 140 | 180 |
| Pears | deep-silt | 90 | 130 |
| Pears | clay | 100 | 140 |
| Pears | other-mineral | 120 | 160 |
| Cherries | light-sand | 140 | 180 |
| Cherries | deep-silt | 90 | 130 |
| Cherries | clay | 100 | 140 |
| Cherries | other-mineral | 120 | 160 |
| Plums | light-sand | 140 | 180 |
| Plums | deep-silt | 90 | 130 |
| Plums | clay | 100 | 140 |
| Plums | other-mineral | 120 | 160 |

### Top Fruit P/K/Mg (Table 7.5)
All top fruit share identical rates:

| Nutrient | Index 0 | 1 | 2 | 3 | 4+ |
|----------|:---:|:---:|:---:|:---:|:---:|
| P2O5 | 80 | 40 | 20 | 20 | 0 |
| K2O | 220 | 150 | 80 | 0 | 0 |
| MgO | 100 | 65 | 50 | 0 | 0 |

### Soft Fruit and Vine Nitrogen (Table 7.6)

| Crop | light-sand | deep-silt | clay | other-mineral |
|------|:---:|:---:|:---:|:---:|
| Blackcurrants | 160 | 110 | 120 | 140 |
| Redcurrants | 120 | 70 | 80 | 100 |
| Gooseberries | 120 | 70 | 80 | 100 |
| Raspberries | 120 | 70 | 80 | 100 |
| Loganberries | 120 | 70 | 80 | 100 |
| Tayberries | 120 | 70 | 80 | 100 |
| Blackberries | 120 | 70 | 80 | 100 |
| Vines | 60 | 0 | 20 | 40 |

### Soft Fruit P/K/Mg (Table 7.7)

**Group 1** (blackcurrants, redcurrants, gooseberries, raspberries, loganberries, tayberries):

| Nutrient | Index 0 | 1 | 2 | 3 | 4+ |
|----------|:---:|:---:|:---:|:---:|:---:|
| P2O5 | 110 | 70 | 40 | 40 | 0 |
| K2O | 250 | 180 | 120 | 60 | 0 |
| MgO | 100 | 65 | 50 | 0 | 0 |

**Group 2** (blackberries, vines):

| Nutrient | Index 0 | 1 | 2 | 3 | 4+ |
|----------|:---:|:---:|:---:|:---:|:---:|
| P2O5 | 110 | 70 | 40 | 40 | 0 |
| K2O | 220 | 150 | 80 | 0 | 0 |
| MgO | 100 | 65 | 50 | 0 | 0 |

### Strawberry Nitrogen (Table 7.8)

By SNS index and soil category. Clay maps to other-mineral.

**Main season:**

| Soil | SNS 0 | 1 | 2 | 3 | 4 | 5+ |
|------|:---:|:---:|:---:|:---:|:---:|:---:|
| light-sand | 60 | 50 | 40 | 30 | 20 | 0 |
| deep-silt | 0 | 0 | 0 | 0 | 0 | 0 |
| other-mineral | 40 | 40 | 30 | 20 | 0 | 0 |

**Everbearers:**

| Soil | SNS 0 | 1 | 2 | 3 | 4 | 5+ |
|------|:---:|:---:|:---:|:---:|:---:|:---:|
| light-sand | 80 | 70 | 60 | 40 | 20 | 0 |
| deep-silt | 40 | 30 | 30 | 20 | 0 | 0 |
| other-mineral | 60 | 50 | 40 | 20 | 0 | 0 |

### Strawberry P/K/Mg (Table 7.9)

| Nutrient | Index 0 | 1 | 2 | 3 | 4+ |
|----------|:---:|:---:|:---:|:---:|:---:|
| P2O5 | 110 | 70 | 40 | 40 | 0 |
| K2O | 220 | 150 | 80 | 0 | 0 |
| MgO | 100 | 65 | 50 | 0 | 0 |

### Hops Nitrogen (Table 7.17)
| Soil | N (kg/ha) |
|------|:---:|
| deep-silt | 180 |
| clay | 200 |
| other-mineral | 220 |

Light-sand soils: not listed in RB209. Raise an error or advise caution.

### Hops P/K/Mg (Table 7.17)

| Nutrient | Index 0 | 1 | 2 | 3 | 4 | 5+ |
|----------|:---:|:---:|:---:|:---:|:---:|:---:|
| P2O5 | 250 | 200 | 150 | 100 | 50 | 0 |
| K2O | 425 | 350 | 275 | 200 | 100 | 0 |
| MgO | 150 | 100 | 50 | 0 | 0 | 0 |

---

## 16. Key Advisory Notes

- **NVZ warning:** Issue when N recommendation exceeds or approaches the N-max limit.
- **Clover risk:** Applying N to grassland with clover inhibits N-fixation and may reduce clover content.
- **Hypomagnesaemia risk:** On grassland, high K applications increase the risk; consider Mg supplementation.
- **Over-liming:** Can lock up trace elements (manganese, boron, copper) on light soils.
- **Combine-drill seedbed limit:** On sandy soils, limit N placed near the seed to avoid scorch.
- **Lime before potatoes:** Raising pH above 5.5 increases common scab risk.
- **Potash split for silage:** Limit spring K2O for 1st cut to 80–90 kg/ha to minimise luxury uptake.
- **Potash split for potatoes:** Consider split K on light soils to reduce leaching.
- **Vegetable seedbed N cap:** Max 100 kg N/ha in seedbed for most vegetable crops.
- **Lettuce/rocket nitrate limits:** Avoid excess N to minimise tissue nitrate accumulation.
- **Leeks NVZ closed period:** No fertiliser N during NVZ closed period without written FACTS advice.
- **Celery top dressing:** Always requires 75–150 kg N/ha top dressing 4–6 weeks after planting.
- **Straw management:** Incorporating straw reduces the K recommendation vs removing it.
