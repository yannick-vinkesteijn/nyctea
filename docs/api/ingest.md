# Data Ingestion

Schema-aware data reading functions.

## CSV Reading

### read_csv

::: nyctea.ingest.readers.read_csv

## Parquet Reading

### read_parquet

::: nyctea.ingest.readers.read_parquet

## What belongs here

`nyctea.ingest` wraps sources Polars can scan.
With `lazy` resolved to true, `read_csv` and `read_parquet` map to `scan_csv` and `scan_parquet`.
Those read only what they need to resolve the schema, such as a CSV header or a Parquet footer, and defer reading the data until the query runs.
The out-of-core claim rests on that.
With `lazy=False` they call `read_csv` and `read_parquet`, which load the whole file.

Polars can scan these, so a reader for any of them would fit:

```
scan_csv   scan_parquet   scan_ipc      scan_ndjson         scan_delta
scan_lines scan_iceberg   scan_pyarrow_dataset              scan_arrow_c_stream
```

It cannot scan these, and a reader for one would have to read the whole source into memory before validation began:

```
read_excel   read_ods   read_json   read_avro   read_database   read_database_uri
```

For JSON that is a property of the format rather than a gap in Polars.
A JSON array is a single document, so you cannot reach row 500 without parsing everything before it.
`scan_ndjson` exists because newline-delimited JSON is one document per line, which can be read in pieces.

So a new reader here should map to a `scan_*` function.
Anything that can only be read eagerly belongs in the caller's code, where the cost is visible, rather than behind an interface whose other members are lazy.
Nothing stops you passing an eagerly-read `DataFrame` to `schema.validate`; the boundary is about what this module promises.

Checked against Polars 1.43.

## Usage Examples

### Reading CSV with String Types (Recommended)

This is the recommended approach for validation workflows:

```python
from nyctea.ingest import read_csv
from nyctea import SchemaModel

schema = SchemaModel.from_yaml_file("schema.yaml")

# All columns read as strings
lf = read_csv("data.csv", schema, lazy=True)
```

This prevents Polars from inferring types, giving Nyctea full control over type coercion and error handling.

### Reading CSV with Declared Types

Use this when you want Polars to directly cast to the schema dtypes (like Pandera/Patito):

```python
# Polars will cast columns during read
lf = read_csv("data.csv", schema, lazy=True, typed=True)
```

### Handling Synonyms

The readers automatically match physical column names using canonical names and synonyms:

```python
# Schema defines:
# canonical: "passenger_id"
# synonym: "PassengerId"

# CSV has column "PassengerId"
lf = read_csv("titanic.csv", schema, lazy=True)
# Column is automatically matched!
```

### Lazy vs Eager

Control whether to return a LazyFrame or DataFrame:

```python
# LazyFrame (recommended for large data)
lf = read_csv("data.csv", schema, lazy=True)

# DataFrame (eager evaluation)
df = read_csv("data.csv", schema, lazy=False)

# Use schema default
lf_or_df = read_csv("data.csv", schema)  # Uses nyctea.Config.lazy()
```

## Advanced Usage

### Multiple Files

```python
from nyctea.ingest import read_parquet

# Read multiple Parquet files
lf = read_parquet(["part1.parquet", "part2.parquet"], schema, lazy=True)
```

### Custom Schema Overrides

For advanced use cases, you can access the schema override dict:

```python
import polars as pl
from nyctea import SchemaModel

schema = SchemaModel.from_yaml_file("schema.yaml")

# Build custom overrides
schema_overrides = {}
for name, col_schema in schema.columns.items():
    schema_overrides[name] = pl.Utf8
    for synonym in col_schema.synonyms:
        schema_overrides[synonym] = pl.Utf8

# Use directly with Polars
lf = pl.scan_csv("data.csv", schema_overrides=schema_overrides)
```
