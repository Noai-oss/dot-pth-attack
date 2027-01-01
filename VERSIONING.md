# Git-based versioning

The two examples share a Git history. A single tag such as `v1.2.3` gives
both builds a release version, without editing two copies of a version string.
Each project declares `dynamic = ["version"]` and uses its own build backend
to populate the package metadata and `dot_pth_attack.__version__`.

## Where the version comes from

| Step | [setuptools configuration](setuptools/pyproject.toml) | [Hatchling configuration](hatchling/pyproject.toml) |
| --- | --- | --- |
| Build dependency | `setuptools-scm` | `uv-dynamic-versioning` |
| Read Git history | `[tool.setuptools_scm]` uses `root = ".."` to find the repository | `[tool.hatch.version]` selects the plugin, which uses Git from the project directory |
| Write the Python module | `version_file` and `version_file_template` | `[tool.hatch.build.hooks.version]` with `path` and `template` |

Both builds generate `src/dot_pth_attack/_version.py` inside their own
project. Git ignores these files. Each package imports the generated value,
so ordinary imports work without Git installed. If you copy the setuptools
configuration into a project at the repository root, drop `root = ".."`.

## What to expect

These are example results from a clean test repository. The suffix after
`+` identifies the commit and can differ between tools.

| Git state | setuptools-scm | uv-dynamic-versioning |
| --- | --- | --- |
| First commit, no tags | `0.1.dev1+gc08d0978f` | `0.0.1.dev1+c08d097` |
| Same commit tagged `v1.2.3` | `1.2.3` | `1.2.3` |
| One commit later | `1.2.4.dev1+g93187e4f0` | `1.2.4.dev1+93187e4` |

Use the `v` prefix so both tools recognize the tag. For a tag like
`v1.2.3`, Hatchling's version source uses `style = "pep440"` and
`bump = true` to count subsequent commits toward `1.2.4`. A commit in
either directory can change both development versions.

## Check a build

From either project directory in a Git clone, start
`uv run --isolated --locked python` and compare the generated module with
the installed distribution metadata.

```python
from importlib.metadata import version
import dot_pth_attack

print(dot_pth_attack.__version__)
assert dot_pth_attack.__version__ == version("dot-pth-attack")
```

Use a clone with its tags when building from source. A GitHub source ZIP
lacks the Git history these examples use. Both projects include the commit
and tags in [uv's cache keys](https://docs.astral.sh/uv/concepts/cache/#dynamic-metadata)
so adding a tag to the current commit triggers a rebuild.

For more options, see the [setuptools-scm configuration](https://setuptools-scm.readthedocs.io/latest/config/),
[uv-dynamic-versioning version source](https://github.com/ninoseki/uv-dynamic-versioning/blob/main/docs/version_source.md)
and [Hatch version hook](https://hatch.pypa.io/latest/plugins/build-hook/version/).
