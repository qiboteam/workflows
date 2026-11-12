# Analyze

Runs the `poe lint` and `poe lint-warnings` tasks. Set `types` to `true` to
also run a project's optional `poe types` task.

The tasks run in the already installed project environment, which must
provide `ruff` (e.g. through an `analysis` dependency group).

## Usage

```yaml
- uses: qiboteam/workflows/actions/uv/analyze@v3
  with:
    types: true
```
