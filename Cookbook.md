This page contains many examples of ViReaDB usage.

# Creating/Loading Databases
A database is represented as a [`ViReaDB` object](https://niema.net/vireadb/#vireadb.ViReaDB), which handles interfacing with the SQLite3 database that actually stores the data. It handles calling dependency tools (e.g. [samtools](https://github.com/samtools/samtools) and [minimap2](https://github.com/lh3/minimap2)) as well as handling LZMA compression/decompression.

A **new** ViReaDB database can be **created** via the [`create_db` function](https://niema.net/vireadb/#vireadb.create_db) by providing a reference genome, which is stored (LZMA-compressed) in the database.

```python
import vireadb
db = vireadb.create_db('sarscov2.db', 'NC_045512.2.fas')
```

An **existing** ViReaDB database can be **loaded** via the [`load_db` function](https://niema.net/vireadb/#vireadb.load_db).

```python
import vireadb
db = vireadb.load_db('sarscov2.db')
```

**Multiple existing** ViReaDB databases can be **merged** via the [`merge_dbs` function](https://niema.net/vireadb/#vireadb.merge_dbs).

```python
import vireadb
db = vireadb.merge_dbs('merged.db', ['first.db', 'second.db'])
```

# Adding Entries
A **new** sequencing dataset can be **added** to a ViReaDB database via the [`add_entry` function](https://niema.net/vireadb/#vireadb.ViReaDB.add_entry).

If the dataset is a FASTQ or FASTQ.GZ, it will automatically be mapped to the reference genome using minimap2, and the resulting CRAM will be stored in the database.

```python
db.add_entry("sample1", ["sample1_R1.fastq.gz", "sample1_R2.fastq.gz"])
```

If the dataset is a SAM or BAM, it will automatically be converted to CRAM using samtools, and the resulting CRAM will be stored in the database.

```python
db.add_entry("sample2", "sample2.sam")
db.add_entry("sample3", "sample3.bam")
```

If the dataset is a CRAM, it will be stored in the database as-is.

```python
db.add_entry("sample4", "sample4.cram")
```

**All** entries from **another** ViReaDB database can be imported into a ViReaDB database via the [`add_all_entries` function](https://niema.net/vireadb/#vireadb.ViReaDB.add_all_entries).

```python
other_db = vireadb.load_db('other.db')
db.add_all_entries(other_db)
```

# Removing Entries
An **existing** entry can be **deleted** from a ViReaDB database via the [`del_entry` function](https://niema.net/vireadb/#vireadb.ViReaDB.del_entry).

```python
db.del_entry("sample")
```

**All** entries can be **deleted** from a ViReaDB database via the [`clear` function](https://niema.net/vireadb/#vireadb.ViReaDB.clear).

```python
db.clear()
```

# Consensus Genome
A critical feature of ViReaDB databases is that they can compute consensus genome sequences from a given sequencing dataset extremely quickly. Rather than using viral consensus genome sequence pipelines such as [iVar](https://github.com/andersen-lab/ivar), ViReaDB takes advantage of the fact that viral genomes are relatively short, and it instead counts bases and insertions on-the-fly. The counts and consensus genome sequence are then stored in the database (~1.5 MB per sequencing dataset) to enable rapid lookup in the future.

The base and insertion counts can be computed via the [`compute_counts` function](https://niema.net/vireadb/#vireadb.ViReaDB.compute_counts), and the consensus genome sequence can subsequently be computed via the [`compute_consensus` function](https://niema.net/vireadb/#vireadb.ViReaDB.compute_consensus).

```python
db.compute_counts("sample")
db.compute_consensus("sample")
```

# Getting Data
Data can be queried from a ViReaDB database using many available getter functions.

The **metadata** of a ViReaDB database can be obtained via the [`get_meta` function](https://niema.net/vireadb/#vireadb.ViReaDB.get_meta).

```python
meta = db.get_meta()
```