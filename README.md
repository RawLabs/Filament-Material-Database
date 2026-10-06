# Filament Material Database

A working JSON collection of 98 3D printing material records, with mechanical
and thermal properties, notes, and manufacturer source references. Use it to
narrow a material comparison or as input to your own analysis tools.

## Quick start

1. Open [materials_3d_filament.json](materials_3d_filament.json) and search for a
   brand, material name, or polymer family.
2. Compare the properties available for the materials you are considering.
3. Read each record's `source` and `notes`, then check the original datasheet
   for units, test conditions, and missing information.

This is a dataset; there is no app to install. To use it locally, download the
JSON file or clone this repository.

## Use it in Python

Python's standard library can read the file without additional packages:

```python
import json
from pathlib import Path

materials = json.loads(Path("materials_3d_filament.json").read_text())
for material in materials[:5]:
    print(material["brand"], material["name"], material["family"])
```

## Fields

| Field | What it contains |
| --- | --- |
| `id`, `brand`, `name`, `family` | Material identity and polymer family. |
| `density` | Density value recorded from the source. |
| `tensileStrength`, `modulus` | Mechanical properties where available. |
| `poissonRatio` | Poisson's ratio where available. |
| `tg` | Glass transition temperature where available. |
| `source`, `notes` | Source reference and additional context. |

## Background and limitations

The dataset began as part of a larger simulation-tool concept. That application
was paused; the material collection remains available as a standalone resource
for comparison, design reference, and analysis.

Completeness and normalization vary. Check units and test conditions against
the source before comparing values or using them in calculations.
