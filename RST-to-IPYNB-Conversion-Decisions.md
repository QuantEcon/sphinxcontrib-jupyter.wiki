This page documents various decisions made when choosing how to migrate elements from ``RST`` to Jupyter cells. The current approach taken for this project is to conform to the sphinx RST as closely as possible (without introducing a Jupyter directive). While a Jupyter directive would provide a great deal of flexibility it would require modified HTML and PDF generators to support all common document target types. In the future, we would like to support a special directive for users that wish to have full control over generated notebooks and don't require html or pdf output.

## Jupyter Markdown Cells

Jupyter markdown is similar ``Github Flavoured Markdown``

| directive | Jupyter Markdown Syntax Choice |
| ----------|--------------------------------|
| .. image:: | using ``html`` to enable support for ``width``, ``height`` etc. that simpler markdown does not support (See [#45](https://github.com/QuantEcon/sphinxcontrib-jupyter/pull/45))|