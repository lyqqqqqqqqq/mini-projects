# MealRAM v2 — Implementation Plan

## Goal Description

Build **MealRAM v2**, a calm, local-first **weekly grocery planner & component meal-prep companion** built from scratch around an **ingredient-first** workflow (replacing the recipe-centric v1 archived in `v1/`).

The core weekly loop is simple:
1. **Plan a whole week's grocery** (`Weekly Planner`) so that **My Pantry (Long-Term Staples + Weekly Fresh) + This Week's Grocery Cart** is **well-balanced across food groups**, **gentle on digestion**, **Low-GI weighted**, and has **rich fresh variety** (different protein sources, rainbow produce colors, complementary carbs alongside pantry grains, and rotation from last week).
2. **Keep your kitchen organized** (`My Pantry`) with a clear split between **Weekly Fresh** (perishables bought this week) and **Long-Term & Freezer Backups** (dry grains, oils, sauces, spices, plus frozen/canned backups), with a quick **`Low-GI Only (Lunch)`** filter pill.
3. **Curate your personal ingredient library & click-to-prep guides** (`Ingredients`, plus click any ingredient in **Weekly Planner** or **My Pantry**) — clicking any ingredient opens a calm slide-over drawer showing simple ways to prep it (temp, time, basic seasoning, 2–3 short steps, fridge life) **only for ingredients that need prepping** (omitted for seasonings, sauces, oils, and zero-prep pantry toppers), with one-click `Mark Prepped ✓` and `Edit Ingredient`.

---

## Core Workspaces (3 Top-Level Tabs)

### 1. Weekly Planner (Hero Workspace)
- **Live Balance & Variety Dashboard (Combined Kitchen View):**
  - Evaluates **My Pantry (stocked items) + Weekly Cart** together against customizable weekly quotas across **6 core food groups**:
    1. **Proteins** (default target: `3` distinct — encouraging mix of Poultry, Seafood, Eggs/Dairy, Pork, Plant Protein)
    2. **Leafy & Greens** (default target: `2` distinct — gentle greens like spinach, romaine, kale, Swiss chard, bok choy, arugula; gassy brassicas optional)
    3. **Colorful Vegetables** (default target: `3` distinct)
    4. **Fruits** (default target: `2` distinct — fresh & frozen)
    5. **Grains & Starches (Carbs)** (default target: `2` distinct — pairs stocked dry grains like Multi-Grain Mix with complementary whole-food carbs like Kabocha Pumpkin, Butternut Squash, Baby Gold / Yukon Potatoes, Japanese Sweet Potato, Frozen Corn, or Soba Noodles)
    6. **Healthy Fats & Boosters** (default target: `2` distinct)
  - Displays segmented progress bars (`In Pantry` vs `In Weekly Cart` vs `Weekly Target`) so you never re-buy staples you already have.
  - **My Stores (US Access) & Planner Preferences (Live Toggles with Undo):**
    - **My Stores (US Access):** Interactive store toggles for **US Grocery** (standard supermarkets), **Asian Market** (H Mart, 99 Ranch, Mitsuwa, local Chinese/Asian grocers), and **Italian Market** (Italian grocers & Mediterranean specialty markets) — all default ON. Uncheck any store for weeks you want fewer stops; auto-generation and swap lists immediately restrict picks to enabled stores (always keeping at least one store enabled).
    - **Avoid hard-to-find US items** (default ON): skips scarce/regional US ingredients (`availability = 'hard'`, e.g., `celtuce`, `bamboo-shoots`, `water-spinach`) in auto-generation and swap suggestions, and favors year-round `'everyday'` items over `'seasonal'` items (`pea-shoots`, `amaranth-greens`, `tong-hao`, `luffa`, `lotus-root`, `okra`, `plums`, `halloumi`, `mackerel`, etc.) while still letting seasonal picks rotate in occasionally with a clear `Seasonal` badge.
    - **Avoid gassy foods** (default ON): skips gas-producing foods (`broccoli`, `brussels`, `cabbage`, `cauliflower`, `gai-lan`, `broccoli-rabe`, `black-beans`, `red-lentils`, plus any custom item flagged `gassy`) in auto-generation and swap suggestions.
    - **Complement pantry grains** (default ON): when pantry already stocks dry grains (e.g., `Multi-Grain Rice Mix`, `Rolled Oats`), guarantees at least one complementary non-grain carb (`Butternut Squash`, `Acorn / Delicata Squash`, `Spaghetti Squash`, `Japanese Sweet Potato`, `Orange Sweet Potatoes`, `Fresh Taro Root`, `Chinese Yam`, `Kabocha Pumpkin`, `Baby / Yukon Gold Potatoes`, or `100% Buckwheat Soba Noodles`) in the weekly basket.
    - **Prefer Low-GI foods** (default ON): weights `gi = 'low'` ingredients (`+14`) for steady afternoon energy while still leaving room for `medium` GI variety (e.g., Kabocha Pumpkin, Baby Potatoes, Red Beets, Red Grapes) and discouraging `high` GI auto-picks.
    - **Favor freezable & long-lasting fresh** (default ON): shops **fresh ingredients first** (`storage = 'weekly'`), favoring fresh options that freeze well at home or keep `14d+` naturally, while keeping frozen/canned `backup = true` items as pantry/freezer reserves that never crowd out fresh weekly buys.
  - Displays a live **Balance & Variety Breakdown**:
    - **Balance Score** (`0–100`): weighted combination of **Food-Group Coverage (65%)** and **Minerals & Key Nutrients Coverage (35%)** across 8 essential micronutrients (**Iron**, **Calcium**, **Magnesium**, **Potassium**, **Zinc**, **Omega-3**, **Vitamin C**, and **Vit A & Folate** — targeting `2+` distinct food sources per week for each, with hover tooltips listing exact pantry + cart sources)
    - **Variety Score** (`0–100`)
    - **Produce Color Spectrum** (5 colors: Green, Red/Orange, Yellow, Purple/Blue, White/Tan)
    - **Protein Source Diversity** (distinct protein sub-types this week)
    - **Carb Variety** (distinct carb sub-types across pantry + cart, e.g., `Whole Grain, Squash & Pumpkin`)
    - **Low-GI Picks** (count of Low-GI items in basket)
    - **Freezable / 14d+ Picks** (count of home-freezable or `14d+` long-lasting picks in basket)
    - **Week-to-Week Rotation** (`New this week` vs `Repeat from last week`)
    - **Store Stops** (breakdown of this week's basket by primary store stop: `US Grocery`, `Asian Market`, `Italian Market`)
  - Compact **Edit Weekly Targets** controls so targets adapt to household size or travel weeks.
- **Auto-Generate, Lock, Swap & Customize Weekly Basket:**
  - **`Generate Balanced Week`** / **`Regenerate Unlocked`**: deterministically fills remaining food-group gaps while maximizing sub-type diversity, color diversity, and novelty vs. last week, never overwriting locked items and never duplicating well-stocked pantry items.
  - **Food Group / By Store View Toggle & Trip Stops Strip:** Switch between planning by **Food Group** and shopping **By Store** (`US Grocery`, `Asian Market`, `Italian Market`) with a live `Trip Stops` summary strip. Specialty-store items show concise `Asian Mkt` / `Italian Mkt` badges (omitted for everyday US Grocery items to keep rows uncluttered), and non-everyday picks show `Seasonal` or `Hard in US` badges.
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
  - **`Long-Term & Freezer Backups`**: shelf-stable dry staples (grains, oils, vinegars, sauces, spices, nuts/seeds) plus frozen/canned backup reserves (`backup = true`, badged `Backup`), with one-click **`+ Cart`** when you want to add a staple manually. Backups stay ready in your fridge/freezer without blocking fresh weekly buys.
- **Filter & Quick Add:**
  - Tier filter pills (`All`, `Weekly Fresh`, `Long-Term Staples`), **`Low-GI Only (Lunch)`** toggle pill for lunch meal prep, food-group filter dropdown, search input, and a compact top **Quick Add to Pantry** bar.
  - Click any pantry card/row to open the **Prep-First Ingredient Drawer** (showing simple ways to prep it when needed, `Mark Prepped ✓` toggle, pantry/cart controls, and `Edit Ingredient`).

### 3. Ingredients (Editable Reference Database) & Click-to-Prep Drawer
- Full-width searchable, filterable library of ~140 curated ingredients across all 7 groups (`Protein`, `Leafy & Greens`, `Colorful Veg`, `Fruit`, `Grain & Starch`, `Healthy Fat & Dairy`, `Seasoning & Pantry` — including Chinese vegetables & seasonings and Italian market staples like Farro, Ricotta, Parmigiano, Escarole, Radicchio, Broccoli Rabe, Balsamic Vinegar, San Marzano Tomatoes, and Capers alongside Japanese, Korean, Mediterranean, and American staples), store filter (`All Stores` | `US Grocery` | `Asian Market` | `Italian Market`), storage filter (`All` | `Weekly Fresh` | `Long-Term`), and trait filter (`All Traits` | `Easy in US (Year-Round)` | `Seasonal in US` | `Hard to Find in US` | `Low GI (Lunch-Friendly)` | `Gentle (Non-Gassy)` | `Freezer-Friendly` | `Long-Lasting (14d+ / Freeze)` | `Freezer / Canned Backups` | `Flagged Gassy`).
- Each row shows: Name (with specialty store badges like `Asian Mkt` / `Italian Mkt`, US availability badges like `Seasonal` / `Hard in US`, `Low GI` / `Med GI` / `High GI`, `Backup`, and optional `Gassy` badges), Food Group, Sub-type, Color dot, Storage Tier + Shelf Life + `❄️` Freezable indicator, Default Weekly Buy Qty, Primary Solo Prep method + Time (or `No prep needed` for seasonings/oils/zero-prep toppers), and live quick toggles (`In Pantry` / `+ Pantry`, `In Cart` / `+ Cart`).
- **Click any ingredient** (in **Weekly Planner**, **My Pantry**, or **Ingredients**) to open the **Prep-First Ingredient Drawer**:
  - **View Mode (Default):** Shows ingredient traits (GI lunch suitability, storage, freezable, backup, gassy), **Where to Buy (US)** store badges (`US Grocery`, `Asian Market`, `Italian Market`) + **US Availability** badge (`Easy in US`, `Seasonal in US`, `Hard to Find in US`), key minerals & nutrients, notes, quick Pantry/Cart/`Mark Prepped ✓` buttons, and **Simple Ways to Prep** cards **only for ingredients that need prepping** (completely omitted for seasonings, sauces, oils, and zero-prep pantry toppers). Each prep card includes a **Cuisine badge** (`Chinese`, `Cantonese`, `Sichuan`, `Italian`, `Japanese`, `Korean`, `Mediterranean`, `American`, etc.), inline **Cuisine filter pills** when multiple cuisines exist, temp, time, basic seasoning, 2–3 short steps, cooked fridge life, and an optional clickable **Recipe Source** link (e.g., *Made With Lau*, *The Woks of Life*, *Just One Cookbook*, *Maangchi*, *Serious Eats*).
  - **Edit Mode (`Edit Ingredient` or `+ Add Ingredient`):** Edit name, food group, sub-type, color, storage tier, default weekly qty, shelf life, `Glycemic Index (GI)`, `US Availability`, `Available Stores (US)` (`US Grocery`, `Asian Market`, `Italian Market`), `Freezer-friendly`, `Backup item`, `May cause gas`, key minerals & nutrients, notes, and (for non-seasonings) view, edit, add, or remove simple prep methods including **Cuisine**, **Recipe Source**, and **Source URL**.

- **Cross-Device Cloud Sync (Private GitHub Gist, Offline-First):**
  - Calm topbar **`Cloud Sync`** status pill (`Cloud Sync`, `Synced`, `Syncing…`, `Unsynced`, `Sync Conflict`, `Sync Error`) opens the Sync Modal.
  - Uses a single **private (secret) GitHub Gist** (`mealram_v2_state.json`) on your GitHub account — works directly from GitHub Pages with zero backend servers and zero extra accounts.
  - **1-Step Multi-Device Setup:** Paste a GitHub token with only the `gist` scope (direct link in modal). Device 1 auto-creates a private Gist; Device 2 (e.g., phone) auto-discovers the existing `mealram_v2_state.json` Gist by token alone and loads your data.
  - **Safe Offline-First Sync:** Edits always persist immediately to `localStorage`; debounced auto-push (~1.8s) uploads data edits (pure UI filter/tab clicks don't trigger pushes), auto-syncs on load / tab focus (`visibilitychange`) / `online`, detects concurrent multi-device edits and surfaces a non-destructive conflict prompt (`Use Cloud Version` vs `Keep Local & Overwrite Cloud`), and stores the GitHub token strictly in local `mealram_v2_sync_config_v1` (never uploaded to the Gist).
  - **Local JSON Backup:** Includes one-click **`Export JSON`** and **`Import JSON`** inside the Sync Modal (with Undo on import).

---

## Architecture & Data Model

### System Overview

```mermaid
flowchart LR
    UI["Responsive Web UI\n(Weekly Planner / My Pantry /\nIngredients + Click-to-Prep Drawer)"]
    OPT["Deterministic Weekly Planner\n& Variety Scorer"]
    LS[("Local Browser Storage\n(localStorage — Offline-First)")]
    GIST[("Private GitHub Gist\n(mealram_v2_state.json — Cross-Device Sync)")]
    API["Optional Phase 2 Local API\n(/api/ingredients, /api/pantry, /api/planner)"]
    DB[("Optional Phase 2 SQLite DB\ndata/mealram_v2.db")]

    UI <--> OPT
    UI <--> LS
    UI <--> GIST
    UI -.-> API
    API -.-> DB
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
        text gi
        int freezable
        int backup
        int gassy
        text stores_json
        text availability
        text nutrients_json
        text notes
    }

    PLANNER_PREFERENCES {
        text key PK
        int enabled
    }

    PREP_GUIDES {
        text id PK
        text ingredient_id FK
        text method_group
        text label
        text cuisine
        text temp
        text time_label
        text seasoning
        text steps_json
        int keeps_days
        text source_name
        text source_url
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
2. **US Store Access & Availability Filtering (`stores`, `avoid_hard_to_find`):**
   - Only pick ingredients stocked at at least one currently enabled store (`US Grocery`, `Asian Market`, `Italian Market`). Unchecking a specialty store immediately prevents auto-picking items exclusive to that store.
   - When `avoid_hard_to_find` is enabled (default ON), exclude ingredients marked `availability = 'hard'` (scarce/regional in the US such as `celtuce`, `bamboo-shoots`, `water-spinach`) from auto-generation and swap lists.
3. **Gentle-Gut Exclusion (`avoid_gassy`):** When enabled (default ON), exclude ingredients flagged `gassy = true` (broccoli, Brussels sprouts, cabbage, cauliflower, gai lan, broccoli rabe, black beans, red lentils, or any user-flagged item) from auto-generation and swap lists.
4. **Fresh-First Shopping (Backups Stay as Reserves):** Prefer fresh (`storage = 'weekly'`, `backup = false`) items (`+46`). Frozen/canned backup items (`backup = true`) live in **My Pantry → Long-Term & Freezer Backups**, do not reduce fresh weekly produce/protein quotas, and are excluded from weekly auto-picks unless manually added.
5. **Respect Existing Pantry & Complement Pantry Grains (`complement_carbs`):** Count `in_stock` Weekly Fresh items and non-backup Long-Term Staples (`grain`, `fat`) toward weekly food-group quotas so the generator complements—never duplicates—what you already own. When `complement_carbs` is enabled (default ON) and your pantry already holds dry grains (e.g., `Multi-Grain Rice Mix`), guarantee at least one complementary non-grain carb (`Squash & Pumpkin`, `Potato & Tuber`, `Noodle`) in the weekly basket.
6. **Maximize Weekly Balance, Variety, Low-GI, Fresh Longevity & US Sourcing Ease:** For each food group below its weekly target (or needing a complementary carb), score candidate ingredients by:
   - Fresh weekly availability (`+46`), or pantry complementary carbs like 100% Buckwheat Soba (`+38`)
   - Complementary carb bonus when pairing with pantry grains (`+22`)
   - Unrepresented `sub_type` within that food group (`+30`)
   - Unrepresented produce `color` across the week (`+20`, encouraging a 5-color rainbow)
   - **Minerals & Key Nutrients gap filling:** `+18` per completely missing essential mineral/nutrient (`Iron`, `Calcium`, `Magnesium`, `Potassium`, `Zinc`, `Omega-3`, `Vitamin C`, `Vit A & Folate`) and `+10` per under-covered nutrient (`< 2` weekly sources), capped at `+34` per candidate so nutrient density improves balance without sacrificing variety
   - **Low-GI weighting (`prefer_low_gi`, default ON):** `gi = 'low'` (`+14`), `gi = 'medium'` (`0` — allowed freely for dinner/snack variety), `gi = 'high'` (`-24`)
   - **Home-freezable & shelf longevity weighting (`prioritize_long_lasting`, default ON):** fresh `freezable` + `14d+` (`+20`), fresh `freezable` or `21d+` shelf life (`+16`), `14d+` (`+13`), `10d+` (`+8`), while deprioritizing fragile `<= 5d` non-freezable items (`-14`)
   - **US availability weighting:** year-round `everyday` (`+4`), `seasonal` (`-4`, allowing occasional seasonal variety without dominating the basket), `hard` (`-18` when `avoid_hard_to_find` is OFF; excluded when ON). All enabled stores (`US Grocery`, `Asian Market`, `Italian Market`) compete fairly on nutrition, color, GI, and freshness.
   - Novelty vs. `last_week_ids` (`+22` new, `-12` repeat)
   - Penalizing items already well-stocked in My Pantry (`-65`)
   - Deterministic seed tie-breaker (`0..26`) so each click of **Regenerate Unlocked** produces rich week-to-week variety across ~140 curated ingredients.

---

## Prototyping & Production Roadmap

1. **Phase 1 — Interactive Prototype (Current):**
   - Archive v1 in `v1/`.
   - Deliver a complete, self-contained interactive v2 prototype in [docs/mealram_prototype.html](mealram_prototype.html) with `localStorage` persistence, rich curated default database (~45 everyday ingredients with real solo cooking guides), realistic starter pantry (Long-Term Staples + a few Weekly Fresh items), live Weekly Grocery Generator, Swap/Lock/Shopping/Restock + Undo, My Pantry, Prep Mode, and Ingredient Editor.
2. **Phase 2 — Local Full-Stack Production App (Next, once prototype UX is approved):**
   - Scaffold local web app with SQLite persistence (`data/mealram_v2.db`), pure TypeScript planner/scorer engine with Vitest unit tests, and matching UI components.

## Verification Plan
- Open [docs/mealram_prototype.html](mealram_prototype.html) in a real browser and verify:
  - Weekly Planner: confirm `My Stores (US Access)` (`US Grocery`, `Asian Market`, `Italian Market`) and `Avoid hard-to-find US items` work cleanly; uncheck `Asian Market` or `Italian Market` and verify unlocked picks exclude specialty-only items; toggle `Food Group` vs `By Store` view and inspect `Trip Stops`; lock an item, regenerate unlocked, swap an item (verifying hidden counts & store/availability badges), click any cart ingredient to see its prep guide drawer + US sourcing badges, check off items, finish shopping → verify items move to My Pantry with Undo.
  - My Pantry: filter Weekly Fresh vs Long-Term & Freezer Backups and toggle `Low-GI Only (Lunch)`, click a cookable item to view prep steps and toggle `Mark Prepped ✓`, click a seasoning to confirm no prep section appears, flag `Use First`, add a staple to Weekly Cart via `+ Cart`, mark item `Used Up` with Undo.
  - Ingredients: filter by food group, store (`US Grocery`, `Asian Market`, `Italian Market`), storage tier, and traits (`Easy in US`, `Seasonal in US`, `Hard to Find in US`, `Low GI`, `Gentle`, `Freezer-Friendly`, `Backup`, `Flagged Gassy`), click any row to inspect US sourcing + prep ways (or confirm `No prep needed` for seasonings/oils), switch to `Edit Ingredient` to modify stores/availability, and add a custom ingredient.
  - Cloud Sync: open `Cloud Sync`, verify 1-step connect creates a private `mealram_v2_state.json` Gist on Device 1 and auto-discovers & pulls it on Device 2, verify debounced auto-push on data edits (and no spurious push on tab/filter clicks), verify conflict prompt when both devices edit concurrently, verify `Export JSON` / `Import JSON`, and confirm the GitHub token is never included in the synced Gist payload.
