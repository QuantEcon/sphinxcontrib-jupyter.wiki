This page documents various decisions made when choosing how to migrate elements from ``RST`` to Jupyter cells.

## Jupyter Markdown Cells

Jupyter markdown is similar ``Github Flavoured Markdown``

| directive | Jupyter Markdown Syntax Choice |
| ----------|--------------------------------|
| .. image:: | using ``html`` to enable support for ``width``, ``height`` etc. that simpler markdown does not support (See [#45](https://github.com/QuantEcon/sphinxcontrib-jupyter/pull/45))|