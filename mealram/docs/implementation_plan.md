# MealRAM v2 — Implementation Plan

## Goal Description

Build **MealRAM v2**, a calm, local-first **weekly grocery planner & component meal-prep companion** built from scratch around an **ingredient-first** workflow (replacing the recipe-centric v1 archived in `v1/`).

The core weekly loop is simple:
1. **Plan a whole week's grocery** (`Weekly Planner`) so that **My Pantry (Long-Term Staples + Weekly Fresh) + This Week's Grocery Cart** is **well-balanced across food groups** and has **rich variety** (different protein sources, rainbow produce colors, and rotation from last week).
2. **Keep your kitchen organized** (`My Pantry`) with a clear split between **Weekly Fresh** (perishables bought this week) and **Long-Term Staples** (grains, legumes, oils, sauces, spices, frozen backups).
3. **Meal prep effortlessly from what you have** (`Prep Mode`) by selecting ingredients from My Pantry and viewing **very simple individual cooking guides** grouped by cooking method (`Oven / Sheet Pan`, `Stovetop / Pan`, `Rice Cooker / Pot`, `No-Cook / Wash & Prep`) — just temp, time, minimal seasoning, and fridge life, so you can batch-cook components and mix-and-match meals all week.
4. **Curate your personal ingredient library** (`Ingredients`) with editable food groups, storage tiers, default weekly buy amounts, and 1–3 simple solo cooking methods per ingredient.

---

## Core Workspaces (4 Top-Level Tabs)

### 1. Weekly Planner (Hero Workspace)
- **Live Balance & Variety Dashboard (Combined Kitchen View):**
  - Evaluates **My Pantry (stocked items) + Weekly Cart** together against customizable weekly quotas across **6 core food groups**:
    1. **Proteins** (default target: `3` distinct — encouraging mix of Poultry, Seafood, Eggs/Dairy, Plant Protein)
    2. **Leafy & Cruciferous** (default target: `2` distinct)
    3. **Colorful Vegetables** (default target: `3` distinct)
    4. **Fruits** (default target: `2` distinct)
    5. **Grains & Starches** (default target: `2` distinct — typically satisfied by Long-Term Staples unless out/low)
    6. **Healthy Fats & Boosters** (default target: `2` distinct)
  - Displays segmented progress bars (`In Pantry` vs `In Weekly Cart` vs `Weekly Target`) so you never re-buy staples you already have.
  - Displays a live **Variety Breakdown**:
    - **Balance Score** (`0–100`) & **Variety Score** (`0–100`)
    - **Produce Color Spectrum** (5 colors: Green, Red/Orange, Yellow, Purple/Blue, White/Tan)
    - **Protein Source Diversity** (distinct protein sub-types this week)
    - **Week-to-Week Rotation** (`New this week` vs `Repeat from last week`)
  - Compact **Edit Weekly Targets** controls so targets adapt to household size or travel weeks.
- **Auto-Generate, Lock, Swap & Customize Weekly Basket:**
  - **`Generate Balanced Week`** / **`Regenerate Unlocked`**: deterministically fills remaining food-group gaps while maximizing sub-type diversity, color diversity, and novelty vs. last week, never overwriting locked items and never duplicating well-stocked pantry items.
  - **Low-Staple Restock Strip**: surfaces any **Long-Term Staples** marked `Running Low` or `Out` with one-click `+ Add to Cart`.
  - **Per-Item Controls**:
    - **Lock / Unlock** (`🔒`) to pin must-have items across regenerations
    - **Swap** (`⇄`) opens an inline/popover list of smart alternatives in the same food group (highlighting color, sub-type, and whether it's new this week)
    - **Quantity** inline edit (`1.5 lb`, `2 bunches`, etc.)
    - **Remove** (`×`)
    - **Quick Add Item** bar (search any database ingredient or type a custom one-off item + quantity)
- **Shopping Mode & One-Click Restock:**
  - Interactive checkboxes on every cart item (`Check All` / per-item check) with progress count (`X / Y in basket`).
  - **`Finish Shopping → Stock My Pantry`**: moves checked database items directly into **My Pantry** (`Weekly Fresh` or `Long-Term Staples` based on each item's storage tier), records this week's bought IDs as `last_week_ids` for next week's variety rotation, clears purchased items from the cart, and shows an instant one-click **`Undo`** toast.

### 2. My Pantry (Live Kitchen Stock — Weekly Fresh vs. Long-Term Staples)
- **Two-Tier Inventory Architecture:**
  - **`Weekly Fresh`**: perishables bought for the week (proteins, leafy greens, colorful veg, fruits, tofu, yogurt). Displays freshness status (`Fresh`, `Use First`), days on shelf, `Prepped ✓` indicator, and one-click actions (`Use First`, `Used Up`, `Prep`).
  - **`Long-Term Staples`**: shelf-stable & freezer staples (grains, dried/canned beans, oils, vinegars, sauces, spices, nuts/seeds). Displays stock state (`In Stock`, `Running Low`) with one-click **`Running Low`** toggle and **`+ Cart`** shortcut to queue a restock in the Weekly Planner.
- **Filter & Quick Add:**
  - Tier filter pills (`All`, `Weekly Fresh`, `Long-Term Staples`), food-group filter pills, search input, and a compact top **Quick Add to Pantry** bar.
  - Click any pantry card/row to adjust quantity, switch tier/status, or peek at its solo cooking guide.
  - Direct **`Start Meal Prep with Pantry →`** CTA linking straight to **Prep Mode**.

### 3. Prep Mode (Simple Individual Ingredient Cooking Guides)
- **Step 1 — Pick What You're Prepping:**
  - Displays your currently stocked **Weekly Fresh** and **Long-Term Staples** (excluding seasonings that don't need solo cooking) as quick toggle chips/cards, flagging `Use First` items.
  - One-click presets: **`Select Weekly Fresh`**, **`Balanced Batch`** (picks proteins + 1 grain + veggies from pantry), and **`Clear`**.
- **Step 2 — Grouped Parallel Batch-Prep Board:**
  - Automatically organizes selected ingredients into **4 simple cooking method groups** so you can cook in parallel:
    1. **Oven / Sheet Pan** (displays shared oven temperature guidance, e.g., `400–425°F`)
    2. **Stovetop / Pan**
    3. **Rice Cooker / Pot**
    4. **No-Cook / Wash & Prep**
  - Each ingredient card is ultra-concise and practical:
    - Ingredient name, pantry quantity, and **method switcher pills** (e.g., `Oven Roast` | `Air Fryer` | `Steam`) — switching methods immediately moves the card to the corresponding group.
    - **Temp & Time** badge + **Fridge Life** badge (`Keeps 4 days`).
    - **Basic Seasoning** line (e.g., `Olive oil, salt, pepper, garlic powder`).
    - **2–3 short bullet steps** (cut, cook, doneness cue).
    - **`Mark Prepped ✓`** checkbox — syncs `prepped = true` back to **My Pantry** and updates the session progress bar.
- **Mix-and-Match Assembly Hint (Lightweight):**
  - A compact bottom strip showing simple component pairings from what you're prepping (`1 Protein + 1 Grain/Carb + 2 Veggies + 1 Fat/Sauce`) with zero complex recipe overhead.

### 4. Ingredients (Editable Reference Database)
- Full-width searchable, filterable library of ingredients across all 7 groups (`Protein`, `Leafy & Cruciferous`, `Colorful Veg`, `Fruit`, `Grain & Starch`, `Healthy Fat & Dairy`, `Seasoning & Pantry`) and storage filter (`All` | `Weekly Fresh` | `Long-Term`).
- Each row shows: Name, Food Group, Sub-type, Color dot, Storage Tier, Default Weekly Buy Qty, Primary Solo Cooking Method + Time, and live quick toggles (`In Pantry` / `+ Pantry`, `In Cart` / `+ Cart`).
- **Click any row** to open the **Ingredient & Cooking Guide Drawer** (no redundant Edit buttons):
  - Edit name, food group, sub-type, color, storage tier, default weekly qty, shelf life, and notes.
  - View, edit, add, or remove **Simple Solo Cooking Guides** (method group, label, temp, time, basic seasoning, 2–3 steps, cooked fridge life).
- **`+ Add Ingredient`** button to create new custom ingredients.

---

## Architecture & Data Model

### System Overview

```mermaid
flowchart LR
    UI["Responsive Web UI\n(Weekly Planner / My Pantry /\nPrep Mode / Ingredients)"]
    OPT["Deterministic Weekly Planner\n& Variety Scorer"]
    API["Local API Routes\n(/api/ingredients, /api/pantry,\n/api/planner, /api/prep)"]
    DB[("Local SQLite DB\ndata/mealram_v2.db")]

    UI <--> API
    API <--> DB
    API --> OPT
    OPT --> API
```

### Database Schema (`SQLite`)

```mermaid
erDiagram
    INGREDIENTS ||--o{ PREP_GUIDES : has_methods
    INGREDIENTS ||--o| PANTRY_ITEMS : stocked_as
    INGREDIENTS ||--o| WEEKLY_CART_ITEMS : planned_as
    WEEKLY_HISTORY ||--o{ WEEKLY_HISTORY_ITEMS : records
    INGREDIENTS ||--o{ WEEKLY_HISTORY_ITEMS : bought_in

    INGREDIENTS {
        text id PK
        text name
        text food_group
        text sub_type
        text color
        text storage_tier
        text default_qty
        int raw_shelf_days
        text notes
    }

    PREP_GUIDES {
        text id PK
        text ingredient_id FK
        text method_group
        text label
        text temp
        text time_label
        text seasoning
        text steps_json
        int keeps_days
        int sort_order
    }

    PANTRY_ITEMS {
        text ingredient_id PK
        text tier
        text qty
        text status
        text added_date
        int prepped
        text prepped_date
    }

    WEEKLY_TARGETS {
        text food_group PK
        int target_count
    }

    WEEKLY_CART_ITEMS {
        text id PK
        text ingredient_id FK
        text custom_name
        text food_group
        text qty
        int locked
        int checked
        text reason
    }

    WEEKLY_HISTORY {
        text id PK
        text completed_date
        int balance_score
        int variety_score
    }

    WEEKLY_HISTORY_ITEMS {
        text history_id FK
        text ingredient_id FK
        text qty
    }
```

### Deterministic Weekly Generator Rules
1. **Preserve User Intent:** Keep all `locked` items in the current weekly cart unchanged.
2. **Respect Existing Pantry:** Count `in_stock` Weekly Fresh items and `in_stock` Long-Term Staples (`grain`, `fat`) toward weekly food-group quotas so the generator complements—never duplicates—what you already own.
3. **Maximize Weekly Balance & Variety:** For each food group below its weekly target, score candidate ingredients by:
   - Preferring `weekly` storage items for regular weekly shopping (`+40`)
   - Unrepresented `sub_type` within that food group (`+30`, e.g., balancing Poultry + Seafood + Plant Protein)
   - Unrepresented produce `color` across the week (`+25`, encouraging a 5-color rainbow)
   - Novelty vs. `last_week_ids` (`+20`, rotating items week to week)
   - Penalizing items already well-stocked in My Pantry (`-40`)
   - Deterministic seed tie-breaker so each click of **Regenerate Unlocked** produces a fresh, balanced combination.

---

## Prototyping & Production Roadmap

1. **Phase 1 — Interactive Prototype (Current):**
   - Archive v1 in `v1/`.
   - Deliver a complete, self-contained interactive v2 prototype in [docs/mealram_prototype.html](mealram_prototype.html) with `localStorage` persistence, rich curated default database (~45 everyday ingredients with real solo cooking guides), realistic starter pantry (Long-Term Staples + a few Weekly Fresh items), live Weekly Grocery Generator, Swap/Lock/Shopping/Restock + Undo, My Pantry, Prep Mode, and Ingredient Editor.
2. **Phase 2 — Local Full-Stack Production App (Next, once prototype UX is approved):**
   - Scaffold local web app with SQLite persistence (`data/mealram_v2.db`), pure TypeScript planner/scorer engine with Vitest unit tests, and matching UI components.

## Verification Plan
- Open [docs/mealram_prototype.html](mealram_prototype.html) in a real browser and verify:
  - Weekly Planner: auto-generate balanced week, lock an item, regenerate unlocked (locked item persists), swap an item, edit quantity, add custom item, check off items, finish shopping → verify items move to My Pantry (split correctly into Weekly Fresh vs Long-Term Staples), and verify Undo cleanly reverts.
  - My Pantry: filter Weekly Fresh vs Long-Term Staples, flag `Use First` / `Running Low`, add low staple to Weekly Cart, mark item `Used Up` with Undo, quick-add new pantry item.
  - Prep Mode: select ingredients from My Pantry (Weekly Fresh + Long-Term), verify grouping across Oven / Stovetop / Rice Cooker / No-Cook, switch an ingredient's cooking method and verify it re-groups live, check off `Mark Prepped ✓` and confirm sync with My Pantry.
  - Ingredients: filter by food group & storage tier, click a row to edit details and solo cooking steps, add a brand-new ingredient and confirm it immediately appears in Planner, Pantry, and Prep Mode.
