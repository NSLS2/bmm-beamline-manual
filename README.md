# BMM Beamline Manual

Compiled document at
https://nsls2.github.io/bmm-beamline-manual/

The *docs/* folder contains the sphinx source of the manual. 

This repository is instrumented to use Github Actions to compile the
sphinx text to HTML automatically when pushed.  So the manual should
always be as up to date as possible.

This documentation project uses the lovely
[{book}theme](https://sphinx-book-theme.readthedocs.io/en/latest/index.html)
from the [The Executable Book Project](https://ebp.jupyterbook.org/).


## Dependencies

The recommended way to build the manual is with
[Pixi](https://pixi.sh/). From the repository root, run:

```sh
pixi run --locked docs
```

Pixi installs Python, Sphinx, the book theme, and the required extensions
into an isolated `.pixi/` environment. No existing Python or Conda
installation is needed. Open `docs/_build/html/index.html` to view the
result. The environment is locked for Linux, macOS (Intel and Apple
Silicon), and Windows; CI uses Linux.

Dependencies are defined in `pixi.toml`, with exact versions recorded in
`pixi.lock`. After intentionally changing dependencies, run `pixi install`
and commit both files. The older `devtools/conda-envs/docs_env.yaml` is no
longer used by CI.

This still relies on these three package:
1. [sphinx-math-dollar](https://github.com/sympy/sphinx-math-dollar/)
2. [sphinx-subfigure](https://github.com/sphinx-extensions2/sphinx-subfigure)
3. [spinx-book-theme](https://github.com/executablebooks/sphinx-book-theme)

## GitHub Actions

The workflow builds pull requests targeting `master` without publishing.
Pushes to `master` build and publish to the existing `gh-pages` branch.
Manual runs build only unless the **publish** input is enabled; publishing
is restricted to `master`. The repository's Pages source should remain
the `gh-pages` branch.

To test the workflow locally with [act](https://nektosact.com/) and Docker:

```sh
act workflow_dispatch \
  -W .github/workflows/sphinx_docs_to_gh_pages.yaml \
  -P ubuntu-24.04=catthehacker/ubuntu:act-24.04 \
  --input publish=false \
  --container-daemon-socket -
```

Publishing is always disabled under `act`, even if `publish=true` is
supplied. No GitHub token is needed for this local build. The workflow
uses a pinned Ubuntu release, Pixi version, and action revisions so runner
and tooling upgrades can be tested deliberately.

## Hints

If you prefer pip instead of Pixi, you can still build using a Python
virtual environment.

First cd to the docs/ folder and do

    python3 -m venv ./my-venv
	
Then install the dependencies locally by doing:

    ./my-venv/bin/pip install sphinx_math_dollar
    ./my-venv/bin/pip install sphinx_subfigure
    ./my-venv/bin/pip install sphinx_book_theme

After installing the dependencies into the venv, try something like
this:

     make SPHINXBUILD=./my-venv/bin/sphinx-build html


## A note about copyright

This document and the BlueSky data collection profile it covers was
developed primarily by a NIST employee. Pursuant to title 17 United
States Code Section 105, works of NIST employees are not subject to
copyright protection in the United States. Thus this repository may
not be licensed under the same terms as Bluesky itself or its
documentation.
