# E-Commerce Image Skills V3.0

本目录用于给 Codex / GPT / Claude / 设计工作流调用，目标是让电商图制作流程标准化、可复用、可审核。

## 文件结构

```text
skills/
├─ CN_ECOMMERCE_IMAGE_SKILL_V3.md
├─ AMAZON_IMAGE_SKILL_V3.md
├─ STRUCTURE_AUDIT_CHECKLIST.md
├─ COLOR_CALIBRATION_RULE.md
├─ PRODUCT_MASTER_TEMPLATE.md
├─ MAIN_IMAGE_TEMPLATE.md
├─ APLUS_TEMPLATE.md
├─ DETAIL_PAGE_TEMPLATE.md
```

## 使用方式

做国内电商图时，优先调用：

```text
skills/CN_ECOMMERCE_IMAGE_SKILL_V3.md
```

做 Amazon 北美图时，优先调用：

```text
skills/AMAZON_IMAGE_SKILL_V3.md
```

所有项目必须同时遵守：

```text
skills/PRODUCT_MASTER_TEMPLATE.md
skills/STRUCTURE_AUDIT_CHECKLIST.md
skills/COLOR_CALIBRATION_RULE.md
```

## 最高铁律

已有真实白底图时：

AI 负责设计版式，AI 不负责设计产品。

任何改变产品结构、颜色、比例、材质、功能、配件数量的行为，均视为制作失败。
