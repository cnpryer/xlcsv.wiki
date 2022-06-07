Welcome to the xlcsv wiki!


This project aims to build simple CSV IO formatting from Excel files using `openpyxl`.

## `xlcsv`

A micropackage for consuming Excel as CSV.

### Motivation

Excel is a large surface area to support and most of the time CSV is all you need. In `DataFrame` libraries you might read data from Excel, so instead of supporting `read_excel` you can just construct your `DataFrame`s using CSV `StringIO` buffers.

```py
df = pl.read_csv(buffer)
```