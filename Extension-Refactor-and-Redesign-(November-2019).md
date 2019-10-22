This page documents some of the decisions and ideas for the upcoming refactor and redesign of the extension. The aim of this work will be to use the lessons learnt from past decisions and refactor the extension into a more logical design that will be easier to maintain in the long term. The aim of this work will be to release version `1.0`. 

## Builders

1. `jupyter` -> Targets readable Jupyter notebooks
2. `jupyterhtml` -> Targets the assembly / construction of Jupyter notebooks with a heavy use of `html` to support the full set of `RST` options that are available (i.e. advanced tables)
3. `jupytersite` -> Targets the construction of a website (html pages, download notebooks, coverage badges, html themes)
4. `jupyterpdf` -> Targets the construction of PDF files via LaTeX

*Discussion/Questions:*
1. I have differentiated `jupyterhtml` and `jupytersite` but this may not be the best way to go. Perhaps `jupyter` should include an option to support `html_tables` for example so a user can select which `html` elements they would accept in their document. 

each `builder` will have its own entry point and will target different folders in `_build`

## Jupyter Notebook Construction

The primary use case that the `jupyter` builder should be able to support include constructing readeable notebooks with an emphasis on markdown inclusion. These can then be used for generating notebook sets for tutorials, lectures and courses. 

| Option        | Description   | Assigned  | Implemented |
| ------------- | ------------- | --------- | ----------- | 
|       |  |  | |
