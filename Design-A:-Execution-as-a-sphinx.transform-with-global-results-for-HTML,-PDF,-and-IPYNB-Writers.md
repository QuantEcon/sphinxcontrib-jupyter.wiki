# Design: sphinxcontrib-jupyter (Option #1 )

Based on based learning for sphinxcontrib-jupyter this documents what we see as an improved design approach for the extension. 

## Execution

Would need to handle `code-block` directives as transforms and build an interface to `Jupyter` for language agnostic computation of blocks. The use of static output would be possible by turning execution off and adding static assets following code-blocks in much the same way as you would currently using the HTML Writer. 

### Features

1. code execution
1. support for test defined code snippets
1. support for local and `HTML` coverage style reports

This would likely occur in `sphinx transform` phase and connect with a Jupyter kernel based on language defined for that block.

### Sphinx Node Types that are Executable

``.. highlight::``

``.. code-block::`` 

### Resources

1. https://github.com/jpsenior/sphinx-execute-code
2. https://jupyter-client.readthedocs.io/en/stable/index.html

## Notebook Construction (IPYNB)

Translators and builders would become more standardized extensions for converting to a new format such as IPYNB. The focus would be on markdown support.  