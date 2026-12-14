# Research Peptide Chemical Reference Dataset

Identifiers and structural data for 21 research peptides and related compounds, compiled by [Kodiak Peptides](https://kodiakpeptides.com) from published supplier data sheets and public chemical databases.

Each compound has a full reference page in the [Kodiak Peptides Research Library](https://kodiakpeptides.com/research/).

## Files

| File | Contents |
| --- | --- |
| `peptides.csv` | One row per compound |
| `peptides.json` | The same data as JSON |

## Fields

| Field | Description |
| --- | --- |
| `name` | Common name |
| `synonyms` | Other names, separated by semicolons |
| `type` | Compound class |
| `sequence` | Amino acid sequence (one- or three-letter code, with modifications noted) |
| `cas` | CAS registry number |
| `formula` | Molecular formula |
| `molecular_weight` | Average molecular weight (g/mol), calculated from the structure where one is given |
| `smiles` | Canonical isomeric SMILES, where the structure can be represented |
| `reference_url` | Kodiak Peptides Research Library page for the compound |

SMILES strings were generated with RDKit from the stated sequence, and every generated structure was checked against its published molecular formula. Complex conjugates (CJC-1295 with DAC, tesamorelin, PT-141, GHK-Cu) are listed without SMILES.

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may share and adapt this data for any purpose, including commercially, provided you credit **Kodiak Peptides (kodiakpeptides.com)** and link to https://kodiakpeptides.com/research/.

## Citation

> Kodiak Peptides (2026). *Research Peptide Chemical Reference Dataset*. https://kodiakpeptides.com/research/

## Disclaimer

This dataset is a chemical reference for laboratory researchers. It contains no information on biological effects or use in humans. Compounds supplied by Kodiak Peptides are for laboratory research use only and are not for human consumption.
