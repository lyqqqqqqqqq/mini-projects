# Personal Mini Projects

A collection of standalone interactive web prototypes and visualizers.

## Projects

| Project | Folder | Description |
| --- | --- | --- |
| **MealRAM v2** | [`mealram/`](./mealram/) | Ingredient-first weekly grocery planner, pantry manager, and component meal-prep guide. ([Open prototype](./mealram/index.html)) |
| **SkiPhysics Lab** | [`ski-physics/`](./ski-physics/) | Interactive alpine skiing physics visualizer (Snowplow, Stem Christie, Parallel Carving) with 3D force/posture views, top-down kinematics, and Chinese/English toggle. ([Open demo](./ski-physics/index.html)) |

## Repository Layout

```text
.
├── .nojekyll
├── index.html                   # Landing page linking to all mini-projects
├── README.md
├── mealram/
│   ├── AGENTS.md                # MealRAM-specific rules
│   ├── index.html               # Entry redirect to prototype
│   ├── docs/
│   │   ├── implementation_plan.md
│   │   ├── index.html
│   │   └── mealram_prototype.html
│   └── v1/                      # Archived MealRAM v1 snapshot
└── ski-physics/
    └── index.html               # Standalone SkiPhysics Lab app
```

## Local Preview

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

Then open:
- Hub: `http://127.0.0.1:8765/`
- MealRAM: `http://127.0.0.1:8765/mealram/`
- SkiPhysics Lab: `http://127.0.0.1:8765/ski-physics/`

> **GitHub Pages note:** If GitHub Pages was previously set to deploy from `/docs`, switch **Settings → Pages → Build and deployment → Branch** folder from `/docs` to `/ (root)` so the root hub, `/mealram/`, and `/ski-physics/` are all served live.
