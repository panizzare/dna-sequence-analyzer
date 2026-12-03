# DNA Sequence Analyzer

A simple Python tool built with Biopython that fetches a DNA sequence from NCBI using its accession ID and performs basic sequence analysis.

## Features

- Fetch a sequence from NCBI (Entrez) using an accession ID
- Show the sequence ID, length, and the first 50 nucleotides
- Calculate GC content and N content (in %)
- Show the complement and reverse complement (first 50 nucleotides)
- Plot the nucleotide distribution (A, T, G, C, N) as a bar chart
- Simple error handling for invalid IDs

## Requirements

- Python 3
- Biopython
- Matplotlib
- NumPy
- Jupyter Notebook

## Installation

```
pip install biopython matplotlib numpy jupyter
```

## How to Use

1. Download or clone this repository.
2. Open the notebook:
   ```
   jupyter notebook
   ```
3. Open `DNA seq.ipynb`.
4. In the last cell, replace `example@gmail.com` with your own email (NCBI requires this).
5. Run all cells.
6. When asked, enter an NCBI accession ID, for example `NM_000546` (human TP53 gene).

## Example

**Input:**

```
please enter: NM_000546
```

**Output:**

- Sequence ID, length, and the first 50 nucleotides
- GC content and N content
- Complement and reverse complement
- Nucleotide distribution plot

<!-- Add a screenshot of your output here, for example: -->
<!-- ![Nucleotide distribution](images/plot.png) -->

## Tools Used

- Python
- Biopython
- Matplotlib
- NumPy

## Future Work

- Read sequences from a local FASTA file
- Add more analyses (for example, codon usage or translation)

## Author

Paniz Zare
B.Sc. in Biotechnology
GitHub: <your-github-link>
Email: <your-email>
