```python
import polars as pl

from xlcsv import csv_stringio_from_excel


df = pl.read_csv(csv_stringio_from_excel("my-file.xlsx"))
```