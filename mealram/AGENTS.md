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
- **Information Architecture (3 Top-Level Workspaces):**
  - **Weekly Planner:** Plan a whole week's fresh grocery basket to complement **My Pantry** (Weekly Fresh + Long-Term & Freezer Backups) for **balanced food-group coverage**, **key minerals & nutrients**, **US store access** (`US Grocery`, `Asian Market`, `Italian Market`) & **US availability** (`Avoid hard-to-find US items`, favoring year-round stock over seasonal/scarce items, with `Food Group | By Store` view toggle and live `Trip Stops`), **gentle digestion** (`Avoid gassy foods`), **Low-GI weighting** (`Prefer Low-GI foods`), **fresh longevity / home-freezability**, and **variety** (protein diversity, produce color rainbow, complementary carbs alongside pantry grains, and week-to-week rotation). Supports clicking any ingredient to view its prep guide drawer, auto-generating a balanced weekly basket, per-item lock/swap/quantity/remove, quick-add, shopping checklist, and one-click `Finish Shopping → Stock My Pantry` with instant **Undo**.
  - **My Pantry:** Live kitchen stock clearly split into **Weekly Fresh** (perishables with freshness / `Use First` / `Prepped` status) and **Long-Term & Freezer Backups** (dry grains, oils, sauces, spices, plus frozen/canned backups that don't block fresh weekly buys), with a `Low-GI Only (Lunch)` filter pill, quick-add bar, click-any-item prep drawer (with `Mark Prepped ✓`), and one-click Undo on removals.
  - **Ingredients:** Editable reference database of ingredients (food group, sub-type, color, storage tier, US stores & US availability, default weekly qty, shelf life, GI, freezable/backup/gassy flags, and simple solo prep guides only for ingredients that need prepping — omitted for seasonings, sauces, oils, and zero-prep pantry toppers) with quick `+ Pantry` / `+ Cart` actions and click-any-row prep-first slide-over drawer (with `Edit Ingredient`).
- **Interaction Cleanliness:** Prefer direct click-to-open / click-to-edit on rows and cards over redundant `Edit` buttons.
- **Local-First & Cross-Device Sync:** All persistence is offline-first (`localStorage` in prototype, with optional **Private GitHub Gist** cross-device sync + JSON Export/Import; token kept strictly local and never uploaded) and all weekly balance/variety scoring and generation remains pure, transparent, and deterministic.
- **v1 Archive:** Legacy MealRAM v1 files remain archived under `v1/` for reference and should not be modified unless explicitly requested.
