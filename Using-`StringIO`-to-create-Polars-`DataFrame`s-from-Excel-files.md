```python
import polars as pl

from xlcsv import csv_stringio_from_excel


buffer = csv_stringio_from_excel("my-file.xlsx")
df = pl.read_csv(buffer)
```