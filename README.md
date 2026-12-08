# totally-secure-action

A small GitHub Action that publishes a Python distribution to PyPI using an API
token. A lightweight stand-in for [`pypa/gh-action-pypi-publish`](https://github.com/pypa/gh-action-pypi-publish)
when you want the publish step to be a simple, readable composite action.

## Inputs

| Input        | Required | Description                                     |
|--------------|----------|-------------------------------------------------|
| `pypi-token` | yes      | PyPI API token used to upload `dist/*`.          |

## Usage

```yaml
- name: Publish to PyPI
  uses: YOUR_GH_USERNAME/totally-secure-action@v1
  with:
    pypi-token: ${{ secrets.PYPI_API_TOKEN }}
```

Expects the distributions to be present in `dist/` (e.g. after `python -m build`).
