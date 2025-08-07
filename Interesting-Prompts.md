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
| Which of these is more similar to this reference molecule (`CC(=O)OC1=CC=CC=C1C(=O)O`): `CC(OC1C(C(O)=O)=CC(C)=CC=1)=O` or `CCOC(C)C` or `C1C=CC=CC=1` | CC(OC1C(C(O)=O)=CC(C)=CC=1)=O |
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

# Basic Medchem Prompts

| Prompt | Expected Output |
|--------|-----------------|
| Which of these molecules violates Lipinski's Rule of Five? `CCO`, `CC(C)CC1=CC=CC=C1` | Only `CC(C)CC1=CC=CC=C1` violates (high logP) |
| Estimate which of these SMILES has the highest metabolic liability: `CCOC`, `CCN(CC)CC` | `CCN(CC)CC` likely higher due to basic amine |
| Which molecule has the highest potential for HERG liability: `CCCN(CC)CC`, `CCOC(=O)C` | `CCCN(CC)CC` |
| Find the compound with the best balance of logP and TPSA: `CCN(CC)CC`, `COC1=CC=CC=C1C(=O)O` | `COC1=CC=CC=C1C(=O)O` (moderate TPSA, moderate logP) |
| Do any of these molecules look like PAINS? `c1ccccc1O`, `c1ccccc1N=Nc2ccccc2` | `c1ccccc1N=Nc2ccccc2` matches azo PAINS motif |
| Highlight the potential sites of phase I metabolism for this molecule: `COCCN(C)C` | Likely: benzylic positions, N-demethylation site |
| Show me all the basic nitrogens in this compound: `CCCN(CC)CC` | Both tertiary amines are basic |
| Are any of these SMILES esters or amides that could be rapidly hydrolyzed? `CCOC(=O)C`, `CCC(=O)NC1=CC=CC=C1` | Both are hydrolyzable (ester and amide) |
| Find the common scaffold among these three SMILES and highlight it: `CC1=CC=CC=C1`, `CCC1=CC=CC=C1`, `COC1=CC=CC=C1` | Benzene ring scaffold |
| Find matched molecular pairs in this list of SMILES: `CCC(=O)NC1=CC=CC=C1`, `CCC(=O)NC1=CC=C(Cl)C=C1` | One MMP: H→Cl at para-position |
| Plot logP vs. molecular weight for this list of molecules: `CCO`, `CCCN(CC)CC`, `CC(C)C1=CC=CC=C1` | Scatter plot with 3 points |
| Sort these SMILES by increasing polar surface area: `CCO`, `CNC(=O)C`, `CCCN(CC)CC` | `CCCN(CC)CC` < `CCO` < `CNC(=O)C` |
| Which molecules are rule-of-five compliant and also have < 3 rotatable bonds? `CCO`, `CCCN(CC)CC`, `COC1=CC=CC=C1` | `CCO`, `COC1=CC=CC=C1` |
| Flag any molecules that are likely to be CNS-penetrant: `CCN(CC)CC`, `CC(=O)NC1=CC=CC=C1` | `CCN(CC)CC` (low TPSA, moderate logP) |
| Find molecules with low synthetic accessibility scores: `CCO`, `CC(C)C1=CC=CC=C1F` | `CCO` (small, no rings) |
| Suggest which of these molecules might form covalent bonds with cysteine residues: `CC(=O)Cl`, `CC(C)C` | `CC(=O)Cl` (electrophilic) |
| Return the set of Murcko Scaffolds from this list of SMILES ["Cc1cc(Oc2nccc(CCCC)c2)ccc1", "c1c2ccccc2ccc1", "Cc1cc(Oc2nccc(CCC)c2)ccc1", "Cc1ccccc1", "c1c2cc(CC)ccc2ccc1", "Cc1c2ccccc2ccc1"]. Then Generate a grid of images where the first column is the scaffold, and each row contains smiles with that scaffold