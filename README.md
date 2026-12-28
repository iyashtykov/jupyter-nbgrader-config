# Legacy example: nbgrader settings in `nbgrader_config.py`

> For new work use [jupyterlab-nbgrader-examples](https://github.com/iyashtykov/jupyterlab-nbgrader-examples), config `nbgrader-config`:
> JupyterLab, short tasks, ready answers in the **Run** menu. This repository stays for checks with classic Jupyter Notebook.

`.codio-jupyter` is empty, but it is required: it turns nbgrader on.

**Stack:** Jupyter-nbgrader (Ubuntu 18.04).

**Use it:** import the repository as an assignment, publish it, open it as a student, choose **replace jupyter files** in the **Run** menu,
reload the page and press **Mark as Complete**. The command replaces the notebooks with the solved ones from `source/`.

Only test cells are graded automatically: at most 30 of 100 points in `hw3_BVP_2_source` and 22 of 100 in `hw4_ivp_source`.
All other tasks are for manual grading.
