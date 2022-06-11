This project aims to build simple CSV IO formatting from Excel files using [`openpyxl`](https://openpyxl.readthedocs.io/en/stable/).

A micropackage for consuming Excel as CSV.

```python
def excel_to_csv_buffer(
    file_like: Union[str, BytesIO, Path, BinaryIO, bytes],
    sheet_name: Optional[str] = None,
    sheet_index: Optional[int] = None,
    openpyxl_options: Optional[dict] = dict(DEFAULT_OPENPYXL_OPTIONS),
) -> StringIO:
    """Build a reset StringIO buffer of CSV data from Excel.

    Args:
        file_like (Union[str, BytesIO, Path, BinaryIO, bytes]):
            Path to a file or a file-like object. Objects with a
            ``read()`` method, such as a file handler
            (e.g. via builtin ``open`` function) or ``BytesIO``.
        sheet_name (Optional[str], optional): Name of sheet to read.
            Defaults to None.
        sheet_index (Optional[int], optional): Position of sheet in book.
            Defaults to None.
        openpyxl_options (Optional[dict], optional): Extra openpyxl options
            for parsing Excel files.

    Returns:
        StringIO: Reset String IO buffer.
    """
```

## Motivation

Excel is a large surface area to support and most of the time CSV is all you need. In `DataFrame` libraries you might read data from Excel, so instead of supporting `read_excel` you can just construct your `DataFrame`s using CSV `StringIO` buffers.

```py
import polars as pl

from xlcsv import excel_to_csv_buffer


buffer = excel_to_csv_buffer("my-file.xlsx")
df = pl.read_csv(buffer)
```

TODO: add details [here](https://github.com/cnpryer/xlcsv/wiki/Using-%60StringIO%60-to-create-Polars-%60DataFrame%60s-from-Excel-files)