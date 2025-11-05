```
mise trust && mise install
uv venv

cd subproject/
mise trust
uv venv

echo $PATH
```

Expected: `subproject/.venv/bin` before `.venv/bin`. The `mise.toml` in
`subproject` should refine `mise.toml` in `./`.
