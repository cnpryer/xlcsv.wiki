```python
import polars as pl

from xlcsv import excel_to_csv_buffer


buffer = excel_to_csv_buffer("my-file.xlsx")
df = pl.read_csv(buffer)
```