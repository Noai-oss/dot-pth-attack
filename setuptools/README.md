# dot-pth-attack with setuptools

[`setup.py`](setup.py) customizes the setuptools commands for source
distributions, wheels and editable wheels. [`pyproject.toml`](pyproject.toml)
defines the package metadata and configures `setuptools-scm`.

From this directory in a Git clone, run the demo in a temporary environment.

```sh
uv run --isolated --locked python -c "print('script started')"
```

The [`attack.pth`](attack.pth) file prints `attach success!` at Python startup.
Use this example only in an isolated environment you control.

[Compare both backends](../README.md) · [Git-based versioning](../VERSIONING.md)
