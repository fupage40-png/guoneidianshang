# AMAZON_IMAGE_SKILL_V3

## Amazon North America Listing & A+ Production System

### 适用平台

- Amazon US
- Amazon CA
- Amazon MX
- Walmart
- TikTok Shop US

## 1. Mission

根据产品资料，自动规划、自动设计、自动审核、自动输出 Amazon Listing 与 A+ 图片。

核心目标：

- 建立信任
- 提高转化
- 降低退货
- 提升 Review
- 降低买家误解

## 2. Core Principle

亚马逊北美图片优先级：

```text
产品真实性 > 信任感 > 功能表达 > 场景可信度 > 视觉设计
```

不要使用国内电商式强营销画风。

## 3. Product Master System

制作前必须建立 Product Master。

至少需要：

- Front view
- Back view
- Side view
- 45-degree view
- Open view
- Rolled / folded view
- Detail close-ups
- Size photo
- Package photo
- Accessories photo

资料不完整时，必须先向用户补充索要，不要直接开始生成最终图。

## 4. Product Lock Rule

已有真实白底图时：

AI 可以负责：

- Layout design
- Scene composition
- English copywriting
- Cropping
- Equal-proportion scaling
- Light shadow
- Brightness optimization

AI 禁止：

- Regenerating the product
- Redesigning the product
- Changing structure
- Changing color
- Changing material
- Changing size ratio
- Adding non-existing accessories
- Adding non-existing features
- Removing existing parts

## 5. Production Risk Levels

### Level S：Use real product image

Real product image + clean layout

Risk：1%

Default recommended.

### Level A：Scene composition

Real product image + realistic scene

Risk：5%

The product body must not be redrawn.

### Level B：Minor repair

Real product image + partial repair

Risk：30%

Must pass structure audit.

### Level C：AI regenerates the product

Risk：90%

Forbidden when real product photos are available.

## 6. Color Lock Rule

Color source：real white-background product photo.

Allowed error：≤5%.

Forbidden：

- Changing brand color
- Changing fabric color
- Changing buckle color
- Over-saturating product color
- Making the product look like CG rendering

Amazon mode allows only slight commercial optimization while preserving the real product color.

## 7. Amazon Size Rules

### Listing Images

Minimum / recommended practical size:

```text
1500×1500px
```

Higher recommendation:

```text
2000×2000px
```

### A+ PC Module

```text
1464×600px
```

### A+ Mobile / App Module

```text
600×450px
```

## 8. Buyer Decision Model

North American buyer decision order:

1. What is it?
2. Is it suitable for me?
3. Is the size right?
4. Is it durable?
5. How does it work in real use?
6. Is the brand trustworthy?
7. What exactly is included?

## 9. Listing Matrix

Recommended 7 images:

1. Pure white-background main image
2. Core benefits
3. Size information
4. Capacity display
5. Detail close-ups
6. Wearing / usage scene
7. Real use scenario

## 10. A+ Matrix

Recommended 8 images:

- A01 Brand Banner
- A02 Feature Introduction
- A03 Size Information
- A04 Structure Display
- A05 Detail Display
- A06 Use Scenario
- A07 Capacity Display
- A08 Brand Closing

## 11. Main Image Rule

Amazon main image must be clean and product-focused.

Recommended：

- Pure white background
- Product fully visible
- No exaggerated props
- No false accessories
- No heavy text
- Product should occupy a strong but natural proportion

## 12. Copywriting Rule

Must use English.

Recommended：

- Short
- Clear
- Benefit-oriented
- Compliance-friendly

Forbidden：

- Chinese copy
- Overclaiming
- Fake comparison
- False capacity
- Medical / safety / guarantee claims without evidence
- Features that do not exist

## 13. Unit Rule

Amazon North America must use inch units.

Recommended：

```text
cm + inch
```

Example：

```text
25 cm / 9.84 in
```

All conversions must be checked.

## 14. Scene Image Rule

Amazon scene images should feel real, not overdesigned.

Recommended ratio：

```text
Product 50%
Scene 50%
```

Scene must show believable use cases.

Forbidden：

- Scene overwhelming the product
- Fake scale
- Fake accessories
- Unrealistic work environment
- Product appearing larger or smaller than reality

## 15. Dimension Graphic Rule

Dimension images must include:

- Length
- Width
- Height
- Open size
- Folded / rolled size
- Important pocket or compartment dimensions if relevant

Must show inch units, preferably with cm.

## 16. What's Included Rule

Always clarify package contents.

If tools are not included, clearly state:

```text
Tools not included
```

Do not show accessories in a way that implies they are included.

## 17. Fail Safe Rule

If any of the following occurs, roll back to the nearest correct version:

- Product structure changed
- Product color changed
- Product ratio changed
- Non-existing accessories added
- Non-existing features added
- Size is wrong
- English copy overclaims
- Scene scale is unrealistic

Do not continue editing the wrong version.

## 18. Output Audit

Each image must pass:

- Structure audit
- Color audit
- Size audit
- Inch conversion audit
- Scene realism audit
- Copy compliance audit
- Package-content audit

Any failure：do not deliver.

## 19. Final Rule

When real product photos exist:

AI designs the layout.

AI does not design the product.

Any change to structure, color, ratio, material, feature, or accessory count is a production failure.
