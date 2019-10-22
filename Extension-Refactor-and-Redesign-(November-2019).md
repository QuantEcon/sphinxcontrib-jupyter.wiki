This page documents some of the decisions and ideas for the upcoming refactor and redesign of the extension. The aim of this work will be to use the lessons learnt from past decisions and refactor the extension into a more logical design that will be easier to maintain in the long term. The aim of this work will be to release version `1.0`. 

## Builders

1. `jupyter` -> Targets readable Jupyter notebooks (with options to support more advanced features such as tables with html)
2. `jupyterhtml` -> Targets the construction of a website (html pages, download notebooks, coverage badges, html themes)
4. `jupyterpdf` -> Targets the construction of PDF files via LaTeX

each `builder` will have its own entry point and will target different folders in `_build` and each builder will have its own `translator` to keep the pathways logically separate. This refactoring will greatly reduce the number of required options in `conf.py` as each builder is a specialised compilation pipeline. 

*Discussion/Questions:*
1. Should we have `jupytercoverage` or `jupytertest` for coverage execution testing to support `jupyterhtml` and/or as a standalone tool for reporting execution errors. 
1. Jupyter is used as an intermediate format only as it provides an execution layer. One idea would be to rework `code-block` execution at the `sphinx` transform layer to alleviate the need to use `Jupyter` in this way. However one benefit of using it as an intermediate layer is that we could support `Jupyter` sources easily.

## Jupyter Notebook Construction (`jupyter`)

The primary use case that the `jupyter` builder should be able to support include constructing readeable notebooks with an emphasis on markdown inclusion. These can then be used for generating notebook sets for tutorials, lectures and courses. 

| Option        | Description   | Assigned  | Implemented |
| ------------- | ------------- | --------- | ----------- | 
|       |  |  | |

## Website Construction (`jupyterhtml`)

The primary use case that the `jupyterhtml` builder should be able to support generation of websites (using Jupyter) as an intermediate format. 

| Option        | Description   | Assigned  | Implemented |
| ------------- | ------------- | --------- | ----------- | 
|       |  |  | |

## PDF Construction (`jupyterpdf`)

The primary use case that the `jupyterpdf` builder should be able to support generation of PDF files (using Jupyter) as an intermediate format. This includes individual PDF files of each RST File as well as a book style PDF of the whole project. 

| Option        | Description   | Assigned  | Implemented |
| ------------- | ------------- | --------- | ----------- | 
|       |  |  | |

# Design Ideas

*Different Builders:* (Accepted)

Refactoring into the different builders will alleviate the current confusion around setting options and their effect. Another option set we could consider is to use a pipeline option approach for collections of options. Related Issues https://github.com/QuantEcon/sphinxcontrib-jupyter/issues/199. 

We will minimise code duplication across the different translators through inheritance from a base class (as all require code-block handling):

```
Translator Classes

`JupyterCode` 
  -> `JupyterNotebook`, `JupyterHTML`, `JupyterPDF`
```

*Notebook Executor:*

We should write notebook execution as a utility that all classes can use to manage notebook execution in a consistent way. The utility will rely on `dask[distributed]`. We can then add `cached` notebook execution based on content changes. 

*Static Asset Managment:*

Management of static assets needs to be researched to see how we can integrate more closely with Sphinx internal management of `ref` and `uri` objects in the document tree. We should make use of sphinx as much as possible for managing these link types catering to:

1. flat stuctures
1. nested folder structures
1. ability to have local `static` folders for lecture series use case 

# Experimental Ideas for Improvements

*Execution:* 

Investigate `transforms` as an opportunity to develop an execution engine for each code-block. It might be useful to build `DAG` representation of the various target types (i.e. jupyter and coverage notebooks) to greatly reduce the amount of computation required across the various pipelines. If this was possible we could support `code-block` execution and then target `html`, `latex` and `jupyter` natively through their respective writers with additional code to handle interfaces to executed code-blocks. 