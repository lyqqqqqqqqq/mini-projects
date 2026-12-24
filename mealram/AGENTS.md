---
description: Project-wide MealRAM v2 rules for automatic plan synchronization, implementation consistency, and UI/product conventions.
---

# MealRAM v2 Project Rules

## 1. Living Plan Synchronization (Mandatory)
- [docs/implementation_plan.md](docs/implementation_plan.md) is the living architectural specification for MealRAM v2.
- **Whenever any change is made** to features, data fields, balancing/variety logic, UI layout, or workflows (whether in [docs/mealram_prototype.html](docs/mealram_prototype.html) or in application source code), **automatically update `docs/implementation_plan.md` in the same turn** so the architecture, schema, planner rules, and UI sections always match the latest design.

## 2. Automatic End-to-End Implementation
- Whenever the user requests a feature or behavior update—or edits the plan/prototype—**automatically carry the change through all affected layers** in the same workflow:
  1. Update [docs/implementation_plan.md](docs/implementation_plan.md).
  2. Update [docs/mealram_prototype.html](docs/mealram_prototype.html) while in the prototyping phase.
  3. Once the production app is scaffolded, automatically implement the matching changes across database schema, planner/scoring logic, API routes, UI components, and unit tests without waiting for a separate prompt.

## 3. Core Product & UI Conventions (MealRAM v2)
- **Language:** Keep all UI copy strictly in English.
- **Core Philosophy:** Ingredient-first weekly grocery planning + component meal prep. Keep the UI calm, uncluttered, and free of complex multi-step recipe management.
- **Information Architecture (4 Top-Level Workspaces):**
  - **Weekly Planner:** Plan a whole week's grocery to complement **My Pantry** (Long-Term Staples + Weekly Fresh) for **balanced food-group coverage** and **variety** (protein diversity, produce color rainbow, and week-to-week rotation). Supports auto-generating a balanced weekly basket, per-item lock/swap/quantity/remove, quick-add (database or custom), low-staple restock shortcuts, shopping checklist, and one-click `Finish Shopping → Stock My Pantry` with instant **Undo**.
  - **My Pantry:** Live kitchen stock clearly split into **Weekly Fresh** (perishables with freshness / `Use First` / `Prepped` status) and **Long-Term Staples** (grains, legumes, oils, sauces, spices with `In Stock` / `Running Low` + quick `+ Cart` restock). Includes quick-add bar and one-click Undo on removals.
  - **Prep Mode:** Dedicated meal-prep workspace where users pick ingredients from **My Pantry** (Weekly Fresh + Long-Term Staples) and see **very simple individual cooking guides** grouped by cooking method (`Oven / Sheet Pan`, `Stovetop / Pan`, `Rice Cooker / Pot`, `No-Cook / Wash & Prep`) with temp, time, basic seasoning, 2–3 short steps, fridge shelf life, live method switching, and `Mark Prepped ✓` synced back to My Pantry.
  - **Ingredients:** Editable reference database of ingredients (food group, sub-type, color, storage tier, default weekly qty, shelf life, and 1–3 simple solo cooking guides) with quick `+ Pantry` / `+ Cart` actions and click-any-row slide-over editing.
- **Interaction Cleanliness:** Prefer direct click-to-open / click-to-edit on rows and cards over redundant `Edit` buttons.
- **Local-First & Deterministic:** All persistence is local (`localStorage` in prototype, local SQLite in production) and all weekly balance/variety scoring and generation remains pure, transparent, and deterministic.
- **v1 Archive:** Legacy MealRAM v1 files remain archived under `v1/` for reference and should not be modified unless explicitly requested.
