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