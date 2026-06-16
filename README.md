# E-Commerce Image Skills V3.1

This repository stores reusable ecommerce image-production skills for Codex / GPT / Claude workflows.

The goal is to make product image planning, design, auditing, and delivery standardized, reusable, and easy to verify.

## File Structure

```text
skills/
├─ CN_ECOMMERCE_IMAGE_SKILL_V3.md
├─ AMAZON_IMAGE_SKILL_V3.md
├─ STRUCTURE_AUDIT_CHECKLIST.md
├─ COLOR_CALIBRATION_RULE.md
├─ PRODUCT_MASTER_TEMPLATE.md
├─ MAIN_IMAGE_TEMPLATE.md
├─ DETAIL_PAGE_TEMPLATE.md
└─ APLUS_TEMPLATE.md
```

## Usage

For domestic ecommerce images, call:

```text
skills/CN_ECOMMERCE_IMAGE_SKILL_V3.md
```

For Amazon North America images, call:

```text
skills/AMAZON_IMAGE_SKILL_V3.md
```

All projects must also follow:

```text
skills/PRODUCT_MASTER_TEMPLATE.md
skills/STRUCTURE_AUDIT_CHECKLIST.md
skills/COLOR_CALIBRATION_RULE.md
```

## V3.1 Output Rules

- Domestic version: Chinese copy, cm-based dimensions.
- International / Amazon version: English copy, inch / cm dual dimensions.
- Main / secondary images: `1500 x 1500 px`.
- Domestic detail page: `750 x 900 px`.
- Amazon A+ desktop / PC: `1464 x 600 px`.
- Amazon A+ mobile / app: `600 x 450 px`.
- Main image set: 10 images.
- Detail page / A+ structure: 10 images or modules.

## Highest Principle

When real product photos exist:

```text
AI designs the layout.
AI does not design the product.
```

White-background source images must be used as product material only. Do not paste the original white rectangle into the designed canvas. Cut out the product, rebuild the background, and keep structure, color, proportion, material, function, and accessory count truthful.
