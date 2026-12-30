# Large-scale 2DVSBPP benchmark

This repository contains **200 generated instances** of the two-dimensional variable-sized bin packing problem (2DVSBPP). There are 174,000 rectangular items across the dataset. Each instance is provided in two equivalent formats, BPP and JSON.

[Download instances and results as a ZIP](https://github.com/lsun325/2DVSBPP-largescale/archive/refs/heads/main.zip) · [Example BPP](C1/N00160/LS2D_BC_C1_N00160_K20_I01.bpp) · [Example JSON](C1/N00160/LS2D_BC_C1_N00160_K20_I01.json)

## Best observed LNS solutions

[Per-instance utilization](results/instances.csv) · [Packing coordinates](results/layouts/) · [Selection and file formats](results/)

For each instance, we selected the feasible packing with the lowest total bin area across the available large neighborhood search (LNS) runs. The mean utilization of these 200 solutions is **97.9784%**. Runs used different time budgets, seeds and search settings.

## Problem

Pack every item exactly once into rectangular bins. Items must lie within the bin boundaries, have disjoint interiors and retain their original orientation. Edges are parallel to the bin axes. All 20 bin types have unlimited availability.

The cost of a bin is its width times its height. Minimize the total area of all bins used. For a complete packing, utilization is the total item area divided by the total area of the bins used.

## Instance groups

Each class contains five item counts, with ten instances for each count. The ten instances in a group share the same 20 bin types. Bin dimensions can differ across groups.

| Class | Items per instance | Instances | Total items |
|:---|:---|---:|---:|
| [C1](C1/) | 160, 320, 480, 640, 800 | 50 | 24,000 |
| [C2](C2/) | 200, 400, 600, 800, 1,000 | 50 | 30,000 |
| [C3](C3/) | 300, 600, 900, 1,200, 1,500 | 50 | 45,000 |
| [C4](C4/) | 500, 1,000, 1,500, 2,000, 2,500 | 50 | 75,000 |
| **Total** | | **200** | **174,000** |

For example, `C1/N00160/LS2D_BC_C1_N00160_K20_I01.bpp` is the first instance in class C1 with 160 items and 20 bin types. Files with the same stem describe the same instance. Use either format when running an experiment.

## File formats

### BPP

Read the leading integers on each of the first five lines and ignore the trailing labels.

| Line | Fields |
|---|---|
| 1 | Class number |
| 2 | Number of items and number of bin types |
| 3 | Instance number within the group and absolute instance number |
| 4 | Bin widths and heights in pairs, one pair per bin type |
| 5 | Bin costs in the same order as line 4 |
| 6 onward | One item per line, given as width and height |

### JSON

Each file contains the problem settings, a `bin_types` array and an `items` array. Bin entries give the ID, width, height and cost. Item entries give the ID, source ID, width and height. Repeated dimensions represent distinct items. The `provenance` field records how the instance was derived.

## Dataset version and integrity

Version `LS2D_BinCountScaled_K20_v1` preserves the item dimensions and ordering of `LS2D_XY_K20_v1`. Bin dimensions were scaled by group to target approximately 20, 40, 60, 80 and 100 bins on average in an initial packing (seed 2311, no search iterations). These targets describe the generation procedure and impose no constraint on the solution.

[SHA256SUMS](SHA256SUMS) lists the checksums of all 400 input files. To verify a download from the repository root with GNU Coreutils, run `sha256sum -c SHA256SUMS`.
