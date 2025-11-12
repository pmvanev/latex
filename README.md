# LaTeX Repository

## Contents

### 1. AIS Proposal
Space Force SBIR proposal for Adaptive and Intelligent Space Technologies.

Useful example for LaTeX formatting and code snippets.

- **PDF**: [SF25D-T1201_Adaptive_and_Intelligent_Space_Tech_Volume.pdf](AIS_Proposal/latex/SF25D-T1201_Adaptive_and_Intelligent_Space_Tech_Volume.pdf)
- **LaTeX Source**: [SF25D-T1201_Adaptive_and_Intelligent_Space_Tech_Volume.tex](AIS_Proposal/latex/SF25D-T1201_Adaptive_and_Intelligent_Space_Tech_Volume.tex)

### 2. LaTeX Tutorial Document
A comprehensive tutorial document titled "My First LaTeX Document" that serves as an educational resource for learning LaTeX.

- **PDF**: [hello_doc.pdf](presentation/hello_doc/hello_doc.pdf)
- **LaTeX Source**: [hello_doc.tex](presentation/hello_doc/hello_doc.tex)

This document includes extensive comments and examples demonstrating LaTeX features and best practices.

### 3. LaTeX Tutorial Presentation
A Beamer presentation titled "Do I Want to Use LaTeX?" by Phil VanEvery, designed to introduce LaTeX to new users.

- **PDF**: [hello_doc_slides.pdf](presentation/slides/hello_doc_slides.pdf)
- **LaTeX Source**: [hello_doc_slides.tex](presentation/slides/hello_doc_slides.tex)

## Directory Structure

```
.
├── AIS_Proposal/
│   └── latex/              # Space Force SBIR proposal documents
├── presentation/
│   ├── hello_doc/          # LaTeX tutorial document
│   ├── slides/             # LaTeX tutorial presentation
│   └── images/             # Shared images for presentations
└── README.md               # This file
```

## Building the Documents

To compile any of the LaTeX documents:

```bash
# For regular documents
pdflatex document.tex

# For documents with bibliography
pdflatex document.tex
biber document
pdflatex document.tex
pdflatex document.tex

# For Beamer presentations
pdflatex slides.tex
```

## Requirements

- LaTeX distribution (TeX Live, MiKTeX, or MacTeX)
- Required packages: graphicx, amsmath, tikz, beamer, biblatex, and others as specified in each document

## Author

Phil VanEvery

