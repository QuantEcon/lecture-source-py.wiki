# Conversion Issues


| rst  | ipynb  | latex(pandoc) | impacts |  issue description | update | resolved |
|-------|-------------|------|-----------|--------|----------|-------|
| (   | %28 |  | ref construction | Opening bracket in the heading is replaced by %28 in ipynb file for HTML conversion but a bracket in the heading is simply ignored by pandoc and thus creates undefined reference issues  | [extension] make %28 an option `jupyter_target_pdf` | https://github.com/QuantEcon/sphinxcontrib-jupyter/pull/210 |
| )   | %29 |  | headings | A closing bracket in the heading is replaced by %29 in ipynb file for HTML conversion but a bracket in the heading is simply ignored by pandoc and thus creates undefined reference issues  | [extension] make %29 an option `jupyter_target_pdf` | https://github.com/QuantEcon/sphinxcontrib-jupyter/pull/210 |
| :label: abc  | <a id="abc"></a> | - | **math** equations | The HTML links are completely ignored by pandoc thus creating a reference issue if the equations are referenced later in the lecture | [extension] remove html tag and  form new \tag{#}\label{abc} in `jupyter_target_pdf` | https://github.com/QuantEcon/sphinxcontrib-jupyter/pull/210 |
| .. _abc  | <a id="abc"></a> | - | sections | These labels are to refer to some particular part of the lecture and since HTML links are ignored by pandoc so again reference issues | [extension] remove html tag and form new \hypertarget{abc}{} in `jupyter_target_pdf`. When generating matching links referring to hyper target will need to be \hyperlink{abc}{NAME} | https://github.com/QuantEcon/sphinxcontrib-jupyter/pull/210 |
| .. figure:: path/abc.png | <img src=""> |  | figures | Pandoc is ignoring the HTML links and thus ignoring the figures | [extension] ensure make pdf uses jupyter_images_markdown=True to include all images as markdown (scale cannot be used) and issue warning if user tries to set this in conf | https://github.com/QuantEcon/sphinxcontrib-jupyter/pull/211 (check-fix) |
| :ref:`abc <label> | [abc](#label) | Section \ref{label} | internal links | Anything in between [] is replaced by section and also the internal link is broken for the lecture | [extension] write as \hyperlink{abc}{NAME} in `jupyter_target_pdf`  | https://github.com/QuantEcon/sphinxcontrib-jupyter/pull/210 (check fix) |
| :cite:`Rust1996` | [[Rus96]](zreferences.html#rust1996) | \href{zreferences.html\#rust1996}{{[}Rus96{]}} | Citations | The cite key for example(Rus96) and the link is preventing pandoc to identify the exact cite label | [extension] write \cite{Rust1996} when using jupyter_target_pdf  | https://github.com/QuantEcon/sphinxcontrib-jupyter/pull/210 (check robustness) |

| .. figure:: path/abc.png | "![path/abc.png](path/abc.png)  \n",  | \includegraphics{path/abc.png} | images position in pdfs | The images are aligned at left side and in some images(iamges is the last line in markdown) latex is adding path as caption | ipynb should look like - "\\begin{figure}  \n", "\\centering  \n", "![path/abc.png](path/abc.png)  \n", "\\end{figure}  \n"|  |


    "![_static/lecture_specific/about_py/pandas_vs_matlab.png](_static/lecture_specific/about_py/pandas_vs_matlab.png)  \n",


## Revisit once above are implemented to see if required

| rst  | ipynb  | latex(pandoc) | impacts |  issue description | update | resolved |
|-------|-------------|------|-----------|--------|----------|-------|
| :label: abc_xyz | abc-xyz | abc_xyz | labels/citations | The underscores and other special characters like "\" in labels is replaced by - in ipynb's which is creating undefined citations and references at some places in latex |  | no |

**Update** locations should be:
1. `rst` = rst files
1. `extension` = sphinxcontrib-jupyter
1. `converter` = ipynb-latex-pdf conversion