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