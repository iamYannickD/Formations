# Formations

Training material: automating survey plans in AutoCAD with Python.

The script reads a list of survey points (boundary markers) from a text file and draws the plan in AutoCAD automatically: the boundary lines between consecutive points, a square marker at each point, and the point's name.

## Contents

| Path | What it is |
| --- | --- |
| `scripts/projet_plan_auto.py` | Draws the plan from `data/dato.txt` |
| `scripts/projet_plan_auto-1.py` | Variant of the same script |
| `data/data.txt`, `data/dato.txt` | Example points: name, X, Y (projected coordinates, in metres) |

## Input format

One point per line, separated by spaces:

```
B1 775971.147 458324.537
B2 776012.391 458318.339
B3 775985.633 458275.237
```

The points are joined in order, and the last point is joined back to the first to close the parcel.

## Requirements

- Windows with **AutoCAD** installed and open
- Python 3 and [`pyautocad`](https://pypi.org/project/pyautocad/)

```bash
pip install -r requirements.txt
```

## How to run

1. Open AutoCAD with a new or existing drawing.
2. Put your points in `data/dato.txt`.
3. Run:

```bash
python scripts/projet_plan_auto.py
```

Marker size (`t`) and label height (`tmat`) can be changed at the top of the drawing loop.

---

## En français

Support de formation : automatiser la réalisation d'un plan topographique dans AutoCAD avec Python. Le script lit les bornes (nom, X, Y) dans `data/dato.txt`, trace les limites entre bornes successives, dessine chaque borne et écrit son matricule. Il faut Windows, AutoCAD ouvert et le module `pyautocad`.

## Licence

See [LICENSE](LICENSE).
