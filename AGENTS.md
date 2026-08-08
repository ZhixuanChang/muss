# AGENTS.md

MUSS is a fork of [PyMUST](https://github.com/creatis-ULTIM/PyMUST), a Python port of the MATLAB MUST ultrasound-simulation toolbox. The importable package is `muss` (src layout: `src/muss/`); the distribution name in `pyproject.toml` is `zmuss` (`muss`/`MUSS` are taken on PyPI by an unrelated project). Publishing is not planned for now — there is no publish workflow.

## Commands

- Install: `pip install -e .` (build requires git — version comes from `setuptools-scm` git tags).
- There are **no tests, no linter, no typecheck config**. Verify changes by importing the package and/or running a relevant notebook in `examples/` or `tutorials/`.
- Some notebooks need data files from `examples/data/` or `tutorials/P1_P2.zip`.

## Code conventions (MATLAB port — do not "modernize" blindly)

- Function docstrings retain MATLAB `%`-style headers copied from the original toolbox; keep them in sync with the MATLAB semantics when editing.
- Array layout: MATLAB is column-major. Several code paths rely on `order='F'` (e.g. `utils.applyDasMTX`, dasmtx/beamforming code). A missing Fortran-order flag is a known historical bug class — check before changing reshape/flatten calls.
- `utils.Param` / `utils.Options` are `dotdict` subclasses that mimic MATLAB structs and support case-insensitive field names via `ignoreCaseInFieldNames()`. Public API functions take MATLAB-style `*varargin`.
- Helper functions in `utils.py` (`interp1`, `shiftdim`, `isfield`, `mysinc`, ...) exist to mirror MATLAB builtins; prefer using them over reimplementing.
- Parallelism: controlled via `options.setParPool(workers, mode)`; default is a **thread** pool. Process-pool workers must be global-scope wrappers (see `pfieldParallel` in `simus.py`) — nested closures are not picklable.
- `src/muss/__init__.py` has an `interactiveDevelopment` flag at the top: set it to `True` while developing to skip eager imports so module reloading works; keep it `False` for users.
- `utils.getDopplerColorMap()` unpickles `src/muss/Data/colorMap.pkl` at runtime — treat `Data/` as required package data.

## Repo layout notes

- `pyproject.toml` is the only build config (`setup.py` was removed as legacy); its Homepage URL points to the original MATLAB MUST toolbox site, kept as attribution.
- `AbstractIUS/` and `Matlab examples/` (note the space in the name) contain papers/figures and reference MATLAB scripts, not build inputs.
- Historical "PyMUST" mentions in README/tutorials refer to the upstream origin — keep them; self-references use MUSS/`muss`.
