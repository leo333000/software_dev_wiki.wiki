## Logging

---

Before, with the `print` function.

```python
    polygons_dict: dict[str, Polygon] | None = compute_polygons()

    if polygons_dict is None:
        print("Error during polygons computation!")
    print("Polygons have been computed.")
    print('POLYGON DIC--', polygon_dic)
```

Problems:

1. :x: There is no way to differentiate different types of messages
1. :x: There is no way to switch off the output
1. :x: You always output to `stdout` by default.

---

After, with the `logging` module.

```python
    polygons_dict: dict[str, Polygon] | None = compute_polygons()

    if polygons_dict is None:
        logging.error("Error during polygons computation!")

    logging.info("Polygons have been computed")
    logging.debug(f"{polygon_dict=}")
```

Improvements:

1. :heavy_check_mark: You can differentiate different types of messages: ERROR, INFO, DEBUG...
1. :heavy_check_mark: You can configure the logging to ignore messages above a certain level (eg debug)
1. :heavy_check_mark: You can output to `stdout`, as well to log files, and have more control.

---

Warning: Do not use f-strings in logging, if you expect the log line to be costly to evaluate, especially for "debug" logs. If your debug log is meant to stay, use lazy formatting instead. The f-string is useful for short-lived logs, when you don't want to type the name of the variable twice.

```python
    logging.debug("polygon_dict=", polygon_dict)
```

Note that for simple end applications, logging using the `logging` module is fine, however if your application grows and you want more fine-grain control over the logging, then use loggers.

See [Logging HOWTO](https://docs.python.org/3/howto/logging.html) on the official Python documentation.

---

## Configuration with TOML

```python
import tomli


class YourProjectConfigurationException(Exception):
    """Generic exception related to the project's configuration issues."""


def load_toml(path: Path) -> dict[str, Any]:
    with open(path, mode="rb") as fp:
        return tomli.load(fp)
```

---

### Example 1: Avoid hardcoding personal configuration

_In the Python code, at the top of a file_

```python
# GDAL environment variable
os.environ['PROJ_LIB'] = '/home/jdelaney/miniconda3/envs/WASP/share/proj'
```

This line is personal and developer-specific. A good idea would be to store configuration in a developer specific file.

---

_In dev_eschalk.toml_

```python
[environment]
PROJ_LIB = '/home/jdelaney/miniconda3/envs/WASP/share/proj'
```

_In the Python code_

```python
def get_proj_lib(developer_name: str) -> Path:
    config = load_toml(Path(f"resources/configuration/dev_{developer_name}.toml"))

    proj_lib = config["environment"].get("PROJ_LIB", None)

    if proj_lib is None:
        raise YourProjectException("The proj lib was not found in configuration")

    return Path(proj_lib)

# The parameter could come from a command line argument, for example.
proj_lib_path = get_proj_lib("eschalk")
```

---

### Example 2: Remove imperative code, use declarative configuration

```python
    # Get list of bands for data extraction for each snippet
    band_list = None
    if self.product.product_level == 'L2A':
        # Setting meta names for accessing bands within product for L2A product
        band_list = ['B02', 'B03', 'B04', 'B05', 'B06', 'B07', 'B08', 'B8A', 'B09', 'B11', 'B12', 'SCL']
    elif self.product.product_level == 'L1C':
        band_list = ['B01', 'B02', 'B03', 'B04', 'B05', 'B06', 'B07',
                        'B08', 'B8A', 'B09', 'B10', 'B11', 'B12']
```

This logic is hardcoded. It should belong to a declarative configuration file.

You cannot add another product level, or change the configured band list without changing the code.

---

```toml
[bands]
L2A = ['B02', 'B03', 'B04', 'B05', 'B06', 'B07', 'B08', 'B8A', 'B09', 'B11', 'B12', 'SCL']
L1C = ['B01', 'B02', 'B03', 'B04', 'B05', 'B06', 'B07', 'B08', 'B8A', 'B09', 'B10', 'B11', 'B12']
```

```python
def get_band_list(product_level: str):
    config = load_toml(Path("resources/configuration/config.toml"))

    band_list = config["bands"].get(product_level, None)

    if band_list is None:
        raise YourProjectException("Given product level was not found in configuration")

band_list = get_band_list("L2A")
```

---