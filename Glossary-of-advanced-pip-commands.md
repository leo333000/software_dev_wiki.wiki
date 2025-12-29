## pip versioning
`pip install <package_name>==` -> will show all possible package versions for names package

`pip freeze` -> view versions of all packages in environment

`pip show <package_name>` -> view version and info on specific package


## get python working directory:

`$ python -c "import sys; print('\n'.join(sys.path))"`



## run mypy

`$ mypy path/typedefs.py`


## sphinx docs generation(you need to make a folder built_docs)

`!sphinx-build docs built_docs`


## efficiently install dependancies gbaty

to install all dependancies at once, `!pip install .[dev]` or use `[tests]` for testing dependancies , and `[docs]` for documentation plugins


## pre-commit

`!pre-commit run path/typedefs.py`

remember to add .pre-commit-config.yaml

`!pre-commit run --all-files`


## installing packages in editable mode

`pip install -e <package>`


## jupyter notebook

convert notebook to markdown: `$ jupyter nbconvert <my_nb.ipynb> --to markdown --output <my_nb.md>`


## versioning packages in pyproject.toml

Hi,
A quick note: if you're adding dependencies that are only used for notebooks or documentation, please remember to put these dependencies in subgroups in the pyproject file, like this:

`notebook = ["eopf[notebook] >= xxx", "dep1", "dep2", ...]`

`doc = ["eopf[doc] >= 1.0.1"]`

Instead of including them in the main dependencies of the processor.

Those who will deploy the processors on computing clusters thank you in advance.

Cheers
_Message from Guillaume Baty (translated from french), coworker_