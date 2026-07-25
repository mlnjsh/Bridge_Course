# Bridge Course — Interactive Math for Data Science

A collection of self-contained, interactive HTML lessons and mini-apps built as a
bridge course into the mathematical foundations of data science (BITS Pilani).
Every file is a standalone web page — no build step, no server, no dependencies.
Open any `.html` file in a browser and it just runs.

## Live lectures

| File | Topic |
|------|-------|
| `Live_Lecture_4.html` | Coordinate Geometry |
| `Live_Week_5_Conic_Sections.html` | Conic Sections |
| `Live_Week_6_Progressions.html` | Progressions |
| `Live_Lecture_8_limits.html` | Module 4 · Limits |
| `Live_Lecture_9_Math_Foundations.html` | Mathematical Foundations for Data Science |
| `Live_Lecture_10_Differentiation.html` | Differentiation |

## Calculus & plotting labs

| File | Topic |
|------|-------|
| `plot-points-curve.html` | From Points to a Curve — plotting `y = f(x)` |
| `plot-surface-3d.html` | From Points to a Surface — plotting `z = f(x, y)` |
| `Gradient_Descent_Fitting_Plane.html` | Gradient Descent — fitting a plane |
| `Part-I-Calculus-Lab-Oxford-Slate.html` | Calculus to Gradient Descent — an interactive lab |

## Apps

### `StraightLinesApp/` — Coordinate Geometry
| File | Purpose |
|------|---------|
| `index.html` | Entry point for the coordinate geometry course |
| `lines.html` | Straight Lines — interactive deck |
| `circles.html` | Circles — interactive deck |
| `combined.html` | Combined coordinate geometry deck |
| `design_prototype.html` | Straight Lines & Circles — design prototype |
| `Live_Lecture_4.html` | Coordinate Geometry lecture |

### `ConicSectionsApp/` — Conic Sections
| File | Purpose |
|------|---------|
| `conics.html` | Conic Sections — interactive course |
| `Conic_Sections_Course.html` | Conic Sections — interactive course |

## Viewing the lessons

**Locally** — download or clone the repo and open any `.html` file directly in your
browser:

```bash
git clone https://github.com/mlnjsh/Bridge_Course.git
```

**Online (optional)** — enable GitHub Pages (Settings → Pages → deploy from `main`)
to serve every lesson at `https://mlnjsh.github.io/Bridge_Course/<file>.html`.

## Repository layout

```
.
├── Live_Lecture_*.html / Live_Week_*.html   # lecture decks
├── plot-*.html / *Calculus*.html            # calculus & plotting labs
├── Gradient_Descent_Fitting_Plane.html
├── StraightLinesApp/                         # coordinate geometry app
└── ConicSectionsApp/                         # conic sections app
```
