# dot-pth-attack

Two small Python projects package the same [`attack.pth`](setuptools/attack.pth) file.
It prints `attach success!` when Python starts, even if your script never imports
`dot_pth_attack`.

| Example | Where to look | Git versioning |
| --- | --- | --- |
| [setuptools](setuptools/) | Custom build commands in [`setup.py`](setuptools/setup.py) | `setuptools-scm` |
| [Hatchling](hatchling/) | Build targets in [`pyproject.toml`](hatchling/pyproject.toml) | `uv-dynamic-versioning` |

## Try it

Use a Git clone, [uv](https://docs.astral.sh/uv/) and Python 3.14.
From the repository root, run either command or compare both.

```sh
uv run --directory setuptools --isolated --locked python -c "print('script started')"
uv run --directory hatchling --isolated --locked python -c "print('script started')"
```

Look for `attach success!` **before** `script started`. The message may
appear more than once. Python's
[`site` module](https://docs.python.org/3.14/library/site.html) processes the
`.pth` file during startup.

Both projects use the name `dot-pth-attack` and have separate lockfiles.
[`--isolated`](https://docs.astral.sh/uv/reference/cli/#uv-run--isolated)
gives each run a temporary environment. Reusing a `.venv` with this demo
installed can cause uv to misread the startup message as interpreter data.

> [!CAUTION]
> Keep these examples out of shared and system environments. Use them only
> for research in an environment you control.

See [Git-based versioning](VERSIONING.md) for how each build produces
`dot_pth_attack.__version__`.
