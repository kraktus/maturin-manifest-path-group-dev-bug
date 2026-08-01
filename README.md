# maturin --manifest-path bug with dev group dependencies

## run

 
```
python3 -m venv venv --upgrade-deps && \
source venv/bin/activate && \
python -m maturin develop --manifest-path subfolder/Cargo.toml
```

## expected 

working install

## instead

```
maturin develop --manifest-path subfolder/Cargo.toml
🐍 Found CPython 3.14 at /Github/maturin-manifest-path-group-dev-bug/venv/bin/python
🔗 Found pyo3 bindings
ERROR: pyproject.toml not found. Cannot resolve '--group' option.
💥 maturin failed
  Caused by: pip install --group finished with "exit status: 1"
```


if you remove

```
[dependency-groups]
dev = [
    "maturin>=1.14.1",
]
```

from the `pyproject.toml`, it works again.