# The Menpo Project website

Source for the Menpo Project site, built with [Sphinx](https://www.sphinx-doc.org) and
[MyST-NB](https://myst-nb.readthedocs.io). It is published to GitHub Pages by
`.github/workflows/docs.yml`; no built output is committed.

```
python -m venv .venv && . .venv/bin/activate
pip install -r docs/requirements.txt
sphinx-build -b html docs docs/_build/html          # fast build, no code execution
sphinx-build -b html -D nb_execution_mode=force docs docs/_build/html   # run every code sample
```

Maths is written with `$...$` and `$$...$$` (MathJax).

## Package versions and releases

`docs/requirements.txt` has the tooling and the optional dependencies the examples use; it includes `docs/versions.txt`, which pins the exact
release of each package the site documents (`menpo==0.13.0`, `menpofit==0.9.0`, ...).

The `releases` workflow checks PyPI every day and opens a pull request when a package has a new release (`docs/_tools/bump_versions.py`).
The build of that pull request runs every code sample against the new release, so it fails exactly when a release breaks a page.

The examples that train models run in CI on a small set of annotated FairFace images committed in `docs/_data/faces` (CC BY 4.0, see its
ATTRIBUTION.txt): enough to check that every example runs, not to train a good model. Their test images are menpo's built-in faces.
The figures and numbers that the pages show are made from the LFPW training set (811 images, in the 300-W download), which is not part of this repository
(non-commercial licence; download it from https://ibug.doc.ic.ac.uk/resources/300-W/) and are regenerated with
`MENPO_DOCS_300W=/path/to/300w python docs/_tools/render_examples.py` (see `docs/_ext/menpo_docs_data.py`).
To change the small set, annotate with `lmio image FOLDER` and run `tools/face_set/export_smoke_set.py FOLDER docs/_data/faces`.
