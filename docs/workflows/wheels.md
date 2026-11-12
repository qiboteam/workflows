# `wheels.yml`

The workflow builds the wheels and optionally publishes them to PyPI.

## Usage

```yaml
uses: qiboteam/workflows/.github/workflows/wheels.yml@v3
with:
  # The used os.
  # Mandatory input
  os: "ubuntu-latest"
  # The python version to be installed.
  # Mandatory input
  python-version: "3.12"
  # If 'publish' is true the repository
  # will be published.
  # Default: false
  publish: true

secrets:
  # Token to publish
  # Required only if 'publish' is true
  PYPI_TOKEN: ${{ secrets.PYPI_TOKEN }}
```
