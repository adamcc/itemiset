# UpSet to-do

## Decisions needed
- Rename `pour` — candidates: `drape`, `wrap`, `flood`, `settle`, `spill`. `layers` stays.
- Keep or drop `packing="tidy"`? It moves ~1 cell; outline 346 -> 344 at best.
- `upset.plot()` vs `upset.upset()` — both work now, pick one.

## Code
- Rename `pour` once chosen: package, notebooks, docs table.
- Swap the local `_text_w` for `core.text.text_width`.
- Add `itemiset/upset/examples.py`; the notebooks borrow Euler's `load_example`.

## Docs
- Move `examples/upset_examples.ipynb` -> `nbs/upset/10_tour.ipynb` so it is tested and published.
- Delete `examples/images/upset_01..13.png` after the move.
- Sidebar: split UpSet into Guide / Reference like Euler and treemap.
- Add UpSet to the README.

## Write up the arrangement methods (not yet - later)
- Treat them as named strategies, the way scikit-learn names linkage methods (ward / complete / average / single).
- For each: the rule in one line, placement order, what it guarantees, when it fails, rough cost.
- `layers` - biggest bar first, full shelves across everything to its right.
- `pour` - smallest bar first, each rises from its foot into the lowest free neighbour.
- `tidy` - post-process on top of a packing, not an arrangement of its own.
- `snake` - treemap's single path, sliced into chunks; decide if it belongs in the same family.
- Check every description against the code before it goes in the docs.

## Before committing
- `nbdev-prepare` in the viset env, then `cd js && npm test`.
- Nothing is committed or pushed yet.

## Done
- Merged `main` into `upset-plots`.
- `sort_by="degree"` is the default, in `upset` and `intersections`.
- Added `packing=` to `upset` / `plan_grid`; removed the patch-based demos.
- Dropped the `random_pour` / `tidy` demo section from the examples notebook.
