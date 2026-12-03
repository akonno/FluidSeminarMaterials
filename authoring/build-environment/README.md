# Textbook build environment

This maintainer environment is separate from student/environment.yml, which is
for learner Python and JupyterLab exercises.

## Validated build stack

- Python: 3.13 for local conda builds
- Jupyter Book: 2.2.0
- Bundled MyST CLI: 1.14.0
- Book theme: official myst-to-react@2.1.1 release, pinned by its versioned
  book-theme.zip URL in textbook/myst.yml
- Pandoc and Watchdog: installed from conda-forge

Jupyter Book 2.2.0 bundles MyST CLI 1.14.0. The theme is released separately
and must be pinned explicitly: MyST templates can otherwise update independently
of Jupyter Book. Theme 2.0 adds breadcrumbs and page redirects, and uses a
newer static rendering stack. This repository uses the tested 2.1.1 release.

For GitHub Pages project sites, BASE_URL is the repository path component,
/FluidSeminarMaterials, rather than the site's full origin URL.

## Windows: Miniforge environment

Activate the maintainer environment before building:

~~~powershell
conda activate JUPYTERBOOK
jupyter-book --version
Set-Location textbook
$env:BASE_URL = "/FluidSeminarMaterials"
jupyter-book build --html
~~~

The expected Jupyter Book version is v2.2.0. The MyST CLI version bundled
with that Jupyter Book release is 1.14.0. student/environment.yml is
unrelated to this build environment.

## Linux: create and build

From the repository root, create the environment once, then build the book:

~~~bash
conda env create -f authoring/build-environment/environment.yml
conda activate textbook-build
cd textbook
export BASE_URL="/FluidSeminarMaterials"
jupyter-book build --html
~~~

The conda-forge definition resolves platform-specific runtime packages. Windows,
Linux, and GitHub Actions use the same Jupyter Book and pinned theme versions;
the GitHub Actions runner uses Python 3.14 while local conda builds use Python
3.13.

## GitHub Actions

.github/workflows/build-docs.yml installs jupyter-book==2.2.0 with pip on
its existing Python 3.14 runner. It uses the same pinned theme as local builds
and sets BASE_URL to /FluidSeminarMaterials. The separate pull-request
validation workflow builds without writing to docs/ or publishing the site.

## Updating Jupyter Book or the theme

The pinned versions are a reproducibility measure, not a policy of staying on
these versions indefinitely. Periodically check stable Jupyter Book, bundled
MyST CLI, and theme releases. Test candidates in an isolated environment; do
not independently replace the MyST CLI bundled with Jupyter Book. Before
adopting a candidate, build the complete textbook and regression-check internal
links, page URLs, equations, images, code blocks, and download links. For a
theme major-version update, also inspect appearance, mobile layout, and
navigation. After verification, update the environment definition, the
versioned theme URL in textbook/myst.yml, and the GitHub Actions version
together. Keep the student Python environment separate.

## Local environment rollback snapshots

Machine-specific exports and package lists are kept outside the Git repository.
They can include local paths and platform-specific package URLs, so they are
for local rollback/reference and must not be published. The tracked
environment.yml describes the supported build environment; it is not a
machine-exact rollback snapshot.
