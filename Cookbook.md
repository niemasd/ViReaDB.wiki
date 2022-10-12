This page contains many examples of ViReaDB usage.

# Creating/Loading Databases
A database is represented as a [`ViReaDB` object](https://niema.net/vireadb/#vireadb.ViReaDB), which handles interfacing with the SQLite3 database that actually stores the data. It handles calling dependency tools (e.g. [samtools](https://github.com/samtools/samtools) and [minimap2](https://github.com/lh3/minimap2)) as well as handling LZMA compression/decompression.

## Creating a new ViReaDB database
A new ViReaDB database can be created via the [`create_db` function](https://niema.net/vireadb/#vireadb.create_db) by providing a reference genome, which is stored (LZMA-compressed) in the database.

```python
import vireadb
db = vireadb.create_db('sarscov2.db', 'example/NC_045512.2.fas')
```

## Loading an existing ViReaDB database
An existing ViReaDB database can be loaded via the [`load_db` function](https://niema.net/vireadb/#vireadb.load_db).

```python
import vireadb
db = vireadb.load_db('sarscov2.db')
```

## Merge multiple existing ViReaDB databases
Multiple existing ViReaDB databases can be merged via the [`merge_dbs` function](https://niema.net/vireadb/#vireadb.merge_dbs).

```python
import vireadb
db = vireadb.merge_dbs('merged.db', ['first.db', 'second.db'])
```