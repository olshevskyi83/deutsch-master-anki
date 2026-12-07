# Deutsch Master Grammar for Anki

A Python builder for a compact German grammar deck with Ukrainian explanations and German examples. Source cards are CSV files under `data/`; `build.py` validates them and creates an Anki package with visible topic subdecks.

## Build

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python build.py
```

Output: `output/Deutsch_Master_Grammar_Metallic_SUBDECKS.apkg`. Import the package into Anki. Card styling lives in `css/metallic.css`, and the source schema is `Front,Back,Level,Topic,Tags`.

The builder checks required CSV fields, duplicate cards, card counts, and the deck IDs in the generated collection. See [IMPORT_SUBDECKS.txt](IMPORT_SUBDECKS.txt) for reimport behavior when changing subdeck structure. If testing a changed hierarchy, remove the previous test deck before importing the rebuilt package so old card GUIDs do not keep cards in their former decks.

The project is a work in progress; the repository's existing topic files define its current coverage.
