# dot-pth-attack with Hatchling

[`pyproject.toml`](pyproject.toml) defines the build targets. The wheel target
uses `force-include` to map files to their destinations. The `artifacts` lists
include generated files such as `_version.py`. The version hook writes that
file using the version from `uv-dynamic-versioning`.

From this directory in a Git clone, run the demo in a temporary environment.

```sh
uv run --isolated --locked python -c "print('script started')"
```

The [`attack.pth`](attack.pth) file prints `attach success!` at Python startup.
Use this example only in an isolated environment you control.

[Compare both backends](../README.md) · [Git-based versioning](../VERSIONING.md)
