# Setup with UV

uv syc (or init if first time)
uv add pandas <other libs>
uv run <script.python>

## Register your uv venv as a Jupyter kernel

uv add ipykernel
uv run python -m ipykernel install --user --name my-uv-env --display-name "c3-uv-kernel"