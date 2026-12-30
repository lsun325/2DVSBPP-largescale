# Best observed LNS solutions

[All 200 results](instances.csv) · [Class means](groups.csv) · [Example layout](layouts/C1/LS2D_BC_C1_N00160_K20_I01.csv)

| Class and layouts | Instances | Items | Mean utilization (%) |
|:---|---:|---:|---:|
| [C1](layouts/C1/) | 50 | 24,000 | 97.4781 |
| [C2](layouts/C2/) | 50 | 30,000 | 97.8150 |
| [C3](layouts/C3/) | 50 | 45,000 | 98.2193 |
| [C4](layouts/C4/) | 50 | 75,000 | 98.4011 |
| **All** | **200** | **174,000** | **97.9784** |

## Selection and utilization

For each benchmark instance, we selected one feasible solution minimizing total bin area across the available historical LNS runs. The search covered saved packings from runs with different seeds, parameter settings and time budgets. The number of runs varied by instance. These figures summarize the best solutions observed across those experiments. They give no guarantee of optimality and should be used with care in fixed-budget comparisons.

In [instances.csv](instances.csv), `item_area` sums the areas of all items and `bin_area` sums the areas of all physical bins used. Each instance's utilization is `100 * item_area / bin_area`. The class and overall means give equal weight to each instance and use the unrounded ratios. The `layout` path is relative to this directory.

## Reading a packing

Each CSV in [layouts/](layouts/) has the same file stem as its benchmark input. For example, the [first C1 solution](layouts/C1/LS2D_BC_C1_N00160_K20_I01.csv) places 160 items in 16 bins for the [corresponding input](../C1/N00160/LS2D_BC_C1_N00160_K20_I01.json), giving 96.2514% utilization.

| Field | Meaning |
|---|---|
| `bin_number` | Physical bin number within this solution, starting at 1 |
| `bin_type_id` | Zero-based bin type ID in the input JSON |
| `bin_width`, `bin_height` | Dimensions of the physical bin |
| `item_id` | Zero-based item ID in the input JSON |
| `x`, `y` | Minimum horizontal and vertical coordinates within the bin |
| `width`, `height` | Item dimensions in the original orientation |

Each row places one item. Its rectangle spans from `(x, y)` to `(x + width, y + height)` in the bin's local coordinates. Items may touch along their boundaries. The solver records dimensions, so items with identical dimensions are assigned their matching input IDs in input order as the placements are read.

To reconstruct a solution, group rows by `bin_number` and draw the rectangles in each bin. Count each physical bin once when computing total area, including separate bins of the same type. All published layouts were checked against the inputs for item coverage, dimensions, bin types, containment, non-overlap and total area.
