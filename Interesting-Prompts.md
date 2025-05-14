This page serves as a storage for interesting prompts along with the expected outcome

# Basic RDKit Functionality

| Prompt | Expected Output |
|--------|-----------------|
| Calculate the molecular weight of this molecule: `CC(=O)OC1=CC=CC=C1C(=O)O` | 180.16 |
| What is the topological polar surface area (TPSA) of this molecule: `CN(C)C(=O)c1ccc(C)cc1` | 38.33 |
| Give me the number of rotatable bonds in this SMILES: `CCOC(=O)C1=CC=CC=C1` | 5 |
| What is the logP of this molecule: `CCN(CC)CCOC1=CC=CC=C1Cl` | 3.49 |
| Compute the number of hydrogen bond donors and acceptors for this molecule: `COc1ccc(CO)cc1` | Donors: 1, Acceptors: 2 |
| Find the Tanimoto similarity between these two molecules: `CC(=O)OC1=CC=CC=C1C(=O)O` and `CCC(=O)O` | 0.42 |
| Which of these is more similar to this reference molecule (`CCN(CC)CC`): `CCCN(CC)CC` or `CCOC(C)C` | CCCN(CC)CC |
| Does this molecule contain a carboxylic acid group? `C1=CC=C(C=C1)C(=O)O` | Yes |
| Find all molecules in this list that contain a pyridine ring: `C1=CC=CN=C1`, `C1=CC=CC=C1`, `CC(C)C1=CN=CC=C1` | Matches: C1=CC=CN=C1, CC(C)C1=CN=CC=C1 |
| Highlight the amide substructure in this compound: `CC(=O)NC1=CC=CC=C1` | SVG with highlight |
| Match this SMARTS pattern `[#6][#6](=O)O` in this molecule: `CC(=O)O` | Matched at atoms 0-1-2-3 |
| Count the number of aromatic rings in this molecule: `C1=CC=CC=C1C2=CC=CC=C2` | 2 |
| Kekulize this molecule: `c1ccccc1C(=O)O` | Kekule form with alternating single/double bonds |
| Neutralize this SMILES: `C[NH+](C)C` | CN(C)C |
| Generate the canonical SMILES for this InChI: `InChI=1S/CH4/h1H4` | C |
| Remove stereochemistry from this molecule: `CC(C)[C@H](C(=O)O)N` | CC(C)C(C(=O)O)N |
| Convert this SMILES to InChI and InChIKey: `CCO` | InChI=1S/C2H6O/c1-2-3/h3H,2H2,1H3; InChIKey=LFQSCWFLJHTTHZ-UHFFFAOYSA-N |
| Draw the 2D depiction of this molecule as an SVG: `C1CCC(CC1)N` | SVG image |
| Generate the IUPAC name for this SMILES: `CC(C)CC1=CC=C(C=C1)C(C)C(=O)O` | 2-[4-(2-methylpropyl)phenyl]propanoic acid |
| Convert the SMILES `CCO` into a molblock | Molblock string output |
| Sanitize this molecule and report any issues: `C1=CC=CC=C1C(=O)([O-])` | Report issues |
| Generate 3D coordinates for this molecule: `CC1=CC=CC=C1` | 3D conformer with coordinates |