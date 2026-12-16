# User Interface for statsmodels

A statistics workbench in the browser with statsmodels as its engine: a data
table with modeling types and row states, analyses launched by casting columns
into roles, and reports of outline boxes with linked graphs. Python runs in the
page (Pyodide); the data stay in the browser.

**On the web:** <https://kvotab.se/smui.html>

This repository holds User Interface for statsmodels on its own: the page
`smui.html` and its folder `smui/`, with the files of the site that they use,
at the same paths as in
[kvotab/kvotab.github.io](https://github.com/kvotab/kvotab.github.io), the
site's own repository. It is made from there by a script, so changes and issues
go there; each commit here names the commit it was made from.

## Running it

```sh
python3 resources/tests/serve.py 8000
```

and open <http://127.0.0.1:8000/smui.html>. [smui/README.md](smui/README.md)
says more: what is in the folder, and how to run the tests.

## Licence

Kvot AB's code is under the MIT licence ([LICENSE](LICENSE)); the libraries,
fonts and data it uses keep their own, listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
