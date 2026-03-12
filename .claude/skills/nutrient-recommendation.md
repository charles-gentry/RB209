# Nutrient Recommendation Skill

Provide fertiliser nutrient recommendations for UK agricultural crops using the
RB209 9th edition (Defra/AHDB Nutrient Management Guide). This skill covers
nitrogen (N), phosphorus (P2O5), potassium (K2O), magnesium (MgO), sulfur
(SO3), sodium (Na2O), lime, and organic material nutrient contributions for 74
crop types across arable, grassland, potato, vegetable, and fruit categories.

## When to trigger

Activate this skill when the user asks about:

- Fertiliser or nutrient recommendations for a crop
- How much nitrogen / phosphorus / potassium / etc. to apply
- Soil Nitrogen Supply (SNS) index calculation
- Organic manure nutrient values or application rates
- Lime requirements for a field
- Nitrogen application timing or dressing schedules
- NVZ (Nitrate Vulnerable Zone) rules or N-max limits
- RB209 guidance, tables, or best-practice nutrient management
- Crop nutrient requirements or soil index interpretation
- Break-even ratio (BER) adjustments for cereal nitrogen
- Yield-adjusted nutrient recommendations

## Reference material

The `ref/` directory contains the full AHDB RB209 guidance converted to
markdown. Consult these files for authoritative detail when answering questions:

| File | Coverage |
|------|----------|
| `ref/section1_principles.md` | Principles of nutrient management, soil properties, nutrient indices |
| `ref/section2_organic_materials.md` | Manures, slurries, composts, biosolids — nutrient content and availability |
| `ref/section3_grass_forage.md` | Grassland and forage crop recommendations |
| `ref/section4_arable_crops.md` | Arable crops — cereals, oilseeds, pulses, sugar beet, forage maize |
| `ref/section5_potatoes.md` | Potato crop nutrient management |
| `ref/section6_vegetables.md` | Vegetable and bulb crops (34 types) |
| `ref/section7_fruit_vines_hops.md` | Fruit, vines, and hops (18 types) |
| `ref/NVZ max limits.md` | Nitrate Vulnerable Zone regulations and N-max limits |

## Using the rb209 CLI tool

The repository contains a Python CLI tool (`rb209`) that implements the RB209
recommendation tables. Use it to compute precise numeric recommendations.

### Installation (if not already installed)

```bash
pip install -e /home/user/RB209
```

### Workflow

A typical recommendation requires two steps:

**Step 1 — Determine the SNS index** (choose the appropriate command):

```bash
# Field assessment method (arable crops)
rb209 sns --previous-crop CATEGORY --soil-type TYPE --rainfall LEVEL

# Direct soil mineral nitrogen measurement (arable)
rb209 sns-smn --smn VALUE --soil-type TYPE --crop-group GROUP

# Grass ley history (after ploughing out a ley)
rb209 sns-ley --ley-age AGE --n-intensity LEVEL --management REGIME --year-after N

# Vegetable crops — field assessment
rb209 veg-sns --previous-crop CATEGORY --soil-type TYPE --rainfall LEVEL

# Vegetable crops — SMN measurement
rb209 veg-smn --smn VALUE
```

**Step 2 — Get the recommendation:**

```bash
# Full recommendation (arable, grassland, potato, vegetable crops)
rb209 recommend --crop SLUG --sns-index N --p-index N --k-index N [options]

# Fruit, vines, and hops
rb209 fruit-recommend --crop SLUG --soil-category CAT --p-index N --k-index N [options]
```

### Key commands

| Command | Purpose |
|---------|---------|
| `recommend` | Full NPK + S + Mg + Na recommendation |
| `nitrogen` | Nitrogen only |
| `phosphorus` | Phosphorus only |
| `potassium` | Potassium only (with `--straw-incorporated` option) |
| `sulfur` | Sulfur only |
| `sodium` | Sodium (sugar beet, asparagus, grassland) |
| `timing` | N application timing and dressing schedule |
| `sns` | SNS index from field assessment |
| `sns-smn` | SNS index from soil mineral N measurement |
| `sns-ley` | SNS index from grass ley history |
| `veg-sns` | SNS index for vegetable crops |
| `veg-smn` | SNS index for vegetables from SMN |
| `fruit-recommend` | Full recommendation for fruit/vine/hop crops |
| `fruit-nitrogen` | Nitrogen only for fruit/vine/hop crops |
| `organic` | Nutrient contribution from organic material applications |
| `lime` | Lime requirement to raise soil pH |
| `list-crops` | List all supported crop slugs (`--category` to filter) |
| `list-materials` | List all supported organic materials |

### Important options

- `--format json` — machine-readable JSON output (use for programmatic parsing)
- `--expected-yield T` — yield-adjusted recommendations (t/ha)
- `--ber RATIO` — break-even ratio adjustment for cereal N
- `--straw-incorporated` — reduce K recommendation when straw is incorporated
- `--k-upper-half` / `-ku` — K Index 2+ rate for vegetable crops
- `--mg-index N` — magnesium soil index (defaults to 2)
- `--soil-type TYPE` — for soil-specific N recommendations

### Supported crops

**Arable:** winter-wheat-feed, winter-wheat-milling, spring-wheat, winter-barley,
spring-barley, winter-oats, spring-oats, winter-rye, winter-oilseed-rape,
spring-oilseed-rape, linseed, peas, field-beans, sugar-beet, forage-maize

**Potatoes:** potatoes-maincrop, potatoes-early, potatoes-seed

**Grassland:** grass-grazed, grass-silage, grass-hay, grass-grazed-one-cut

**Vegetables (34 crops):** Run `rb209 list-crops --category vegetable` for full list.

**Fruit/Vines/Hops (18 crops):** Run `rb209 list-crops --category fruit` for full list.

## How to respond

1. **Gather field information** — Ask the user for the necessary inputs if not
   provided: crop type, previous crop, soil type, rainfall area, soil indices
   (P, K, Mg), and whether the field is in an NVZ.

2. **Calculate the SNS index** — Run the appropriate `sns` command and show the
   result to the user.

3. **Generate the recommendation** — Run `recommend` (or `fruit-recommend`) with
   `--format json` to get precise values, then present the results in a clear
   summary including all nutrients and any advisory notes.

4. **Provide context** — Explain the recommendation using the reference material:
   - What the soil indices mean and whether they are at target
   - Why particular nutrient rates were recommended
   - Any NVZ constraints or advisory notes
   - Timing guidance if relevant (run the `timing` command)
   - Organic material contributions if the user mentions manure/slurry

5. **Offer follow-up** — Suggest additional analyses the user might find useful:
   - Nitrogen timing schedule
   - Organic material nutrient credits
   - Lime requirements
   - Yield adjustment if they have expected yield data
   - BER adjustment for cereal crops

## Example interaction

User: "How much fertiliser do I need for winter wheat on a medium soil after
cereals, with P index 2 and K index 1?"

Steps:
1. Calculate SNS: `rb209 sns --previous-crop cereals --soil-type medium --rainfall medium`
2. Get recommendation: `rb209 recommend --crop winter-wheat-feed --sns-index 1 --p-index 2 --k-index 1 --soil-type medium --format json`
3. Get timing: `rb209 timing --crop winter-wheat-feed --n-rate 180 --soil-type medium --format json`
4. Present results with explanation from reference material
5. Ask if they want yield adjustment, BER adjustment, or organic material credits

## Limitations

See `TODO.md` for features not yet implemented, including:
- NVZ N-max limits for vegetable and fruit crops (blocked on Schedule 8 data)
- Asparagus year 3+ variable N rate
- Leaf/fruit analysis reference tables
- Micronutrient guidance (qualitative only in RB209)
