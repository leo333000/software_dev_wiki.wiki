## Python command-line functions


* get python working directory:

`$ python -c "import sys; print('\n'.join(sys.path))"`



* run mypy

`$ mypy path/typedefs.py`



* sphinx docs generation(you need to make a folder built_docs)

`!sphinx-build docs built_docs`

to install all docs at once

`!pip install .[dev]`



* pre-commit

`!pre-commit run path/typedefs.py`

remember to add .pre-commit-config.yaml

`!pre-commit run --all-files`



* installing packages in editable mode

`pip install -e <package>`

## ESchalk python tips and tricks
[ESchalk tips and tricks link]
