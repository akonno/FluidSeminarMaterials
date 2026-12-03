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

## Annual update policy

At the start of each academic year, preferably before classes begin, review the
latest stable releases of Jupyter Book, its bundled MyST CLI, the book theme,
and related build dependencies. Try suitable updates and choose a compatible,
tested combination. Do not update packages just to increase the update
frequency: this is a university teaching repository, so stability, reproducible
builds, and lower maintenance effort during the academic year take priority.

Test candidates in an isolated environment, then use the pull-request CI and
appropriate regression checks before deciding which versions to adopt for that
academic year. Do not independently replace the MyST CLI bundled with Jupyter
Book. Check the complete textbook build, internal links and page URLs,
equations, images, code blocks, and download links. For a major theme update,
also inspect appearance, mobile layout, and navigation. Once adopted, pin the
selected versions explicitly and keep using them during the academic year.

Update during the year only when a security issue, build failure, external
service change, or similar need requires it. Reconsider updates before the
next academic year. Dependabot, Renovate, and other automated dependency-update
tools are not used at present.

For academic year 2026, the adopted versions are Jupyter Book 2.2.0, its
bundled MyST CLI 1.14.0, myst-to-react 2.1.1, actions/checkout v7.0.1, and
actions/setup-python v7.1.0. The next planned review is before classes begin
in academic year 2027. Update the environment definition, the versioned theme
URL in textbook/myst.yml, and GitHub Actions consistently after verification.
Keep the student Python environment separate.

## Local environment rollback snapshots

Machine-specific exports and package lists are kept outside the Git repository.
They can include local paths and platform-specific package URLs, so they are
for local rollback/reference and must not be published. The tracked
environment.yml describes the supported build environment; it is not a
machine-exact rollback snapshot.
