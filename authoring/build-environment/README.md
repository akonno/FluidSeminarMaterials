# Textbook build environment

This maintainer environment is separate from `student/environment.yml`, which is
for learner Python and JupyterLab exercises.

## Pinned build stack

- Python: 3.13 for local conda builds
- Jupyter Book: 2.1.7
- Bundled MyST CLI: 1.11.0
- Book theme artifact: the official `myst-to-react@1.4.1` release's
  `book-theme.zip`, pinned by its download URL in `textbook/myst.yml`
- Pandoc and Watchdog: installed from conda-forge

Jupyter Book 2.1.7 was released with MyST CLI 1.11.0 and the MyST theme release
1.4.1. The theme is downloaded separately from the versioned GitHub release URL;
the unversioned `book-theme` name would otherwise allow a newer template to be
selected independently of the installed CLI.

## Windows: existing Miniforge environment

The existing Windows environment is named `JUPYTERBOOK`. Activate it before
building:

```powershell
conda activate JUPYTERBOOK
jupyter-book --version
Set-Location textbook
$env:BASE_URL = "https://akonno.github.io/FluidSeminarMaterials"
jupyter-book build --html
```

The expected Jupyter Book version is `v2.1.7`. `BASE_URL` should match the
repository's GitHub Pages site. The project environment definition below can be
used to create a fresh maintainer environment; it does not change the student
environment.

## Linux: create and build

From the repository root, create the environment once, then build the book:

```bash
conda env create -f authoring/build-environment/environment.yml
conda activate textbook-build
cd textbook
export BASE_URL="https://akonno.github.io/FluidSeminarMaterials"
jupyter-book build --html
```

The environment manager resolves platform-specific runtime packages, including
Node.js, while keeping Jupyter Book at 2.1.7. The `myst.yml` release URL pins the
same theme on Windows and Linux.

## GitHub Actions

`.github/workflows/build-docs.yml` installs `jupyter-book==2.1.7` with pip in its
existing Python 3.14 runner. This keeps the Jupyter Book/MyST release aligned
with local conda builds. Check the hosted workflow result for each release;
a successful local build alone does not verify the GitHub Actions deployment.

## Updating Jupyter Book or the theme

The pinned versions are the verified release configuration, not a policy of
staying on these versions indefinitely. Check periodically for stable Jupyter
Book, bundled MyST CLI, and theme releases. Test a candidate in an isolated
environment first; do not independently upgrade MyST CLI over the version
provided by Jupyter Book. Before adopting it, build the complete textbook and
regression-check internal links, equations, images, code blocks, and download
links. For a theme major-version update, also inspect appearance and navigation.
After verification, update the environment definition, the versioned theme URL
in `textbook/myst.yml`, and the GitHub Actions pin together so Windows, Linux,
and Actions remain aligned. Keep the student Python environment separate.

The `myst-theme` 2.0 migration is deferred to a separate task after this
publication and should receive its own compatibility and visual review.

## Local environment rollback snapshots

Machine-specific pre-update exports and package lists are kept outside the Git
repository. They can contain local paths and platform-specific package URLs, so
they are for local rollback/reference and must not be published. The tracked
`environment.yml` above describes the supported build environment for creating
a fresh environment; it is not a machine-exact rollback snapshot.
