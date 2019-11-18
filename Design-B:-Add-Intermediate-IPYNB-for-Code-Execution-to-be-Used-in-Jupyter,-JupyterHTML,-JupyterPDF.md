# Design B: Add Intermediate IPYNB for Code Execution to be Used in Jupyter, JupyterHTML, JupyterPDF

This would use sphinx to:

1. generate a notebook of `code-blocks` only
1. execute using `nbconvert`
1. use metatdata on code blocks (hash of block) to add output to `Jupyter`, `JupyterHTML`, `JupyterPDF` sets of `IPYNB` outputs.

