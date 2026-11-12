# `test.yml`

The workflow runs the tests and the documentation examples of the packages managed by uv.
It also can evaluate the coverage and update codecov.

The workflow runs a single OS and Python version: call it from a matrix to
cover more. Doctests are only available on Linux.

Tools are taken from the project environment installed with `uv-extras`: the
`tests` group must provide `pytest` and `pytest-cov`, and the `analysis` group
must provide `ruff` when `analyze` is enabled.

If dependabot is present in the repo and the `codecov_token` is used, this could generate [issues](https://github.com/qiboteam/qibocal/pull/238), since dependabot has no access to the repo secrets.

For public repos, the `codecov_token` is not [required](https://docs.codecov.com/docs/frequently-asked-questions/#where-is-the-repository-upload-token-found), otherwise see [here](https://docs.github.com/en/code-security/dependabot/working-with-dependabot/configuring-access-to-private-registries-for-dependabot) to enable the access.

## Usage

```yaml
uses: qiboteam/workflows/.github/workflows/test.yml@v3
with:
  # The used os.
  # Mandatory input
  os: "ubuntu-latest"
  # The python version to be installed.
  # Mandatory input
  python-version: "3.12"
  # uv sync extra flags to add
  # to package's installation.
  # Default: ""
  uv-extras: "--no-dev --group tests --group analysis"
  # If 'doctests' is true the documentation
  # examples will be tested (Linux only).
  # Default: false
  doctests: true
  # Run the lint job. In a matrix, enable it
  # for a single entry.
  # Default: true
  analyze: true
  # Run the optional Poe `types` task.
  # Default: false
  types: true

secrets:
  # Token to update codecov.
  codecov_token: ${{ secrets.codecov_token }}
```
