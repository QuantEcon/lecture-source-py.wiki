# Conversion Issues


| rst  | ipynb  | latex | impacts |  issue description | update | resolved |
|----|---------|------|-----------|--------|----------|-------|
| (   | %28 |  | headings | A bracket in heading is replaced by %28 in ipynb file for HTML conversion but a bracket in the heading is simply ignored by pandoc and thus creates undefined reference issues  | extension | no |




**Update** locations should be:
1. `rst` = rst files
1. `extension` = sphinxcontrib-jupyter
1. `converter` = ipynb-latex-pdf conversion