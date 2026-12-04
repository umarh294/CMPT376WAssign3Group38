# LogLens

LogLens is a local Python script that counts records in a CSV log file. It can be used to answer questions like “How many error records are in this log?” The count alone cannot tell you what caused an error. LogLens reads the file without changing it, and your log data stays on your computer.

## Requirements

- Python 3.10 or newer. LogLens uses only the Python standard library.
- A CSV file with the headers `timestamp`, `level`, and `message`. The [sample log](data/sample_logs.csv) is ready to use.

## Quick start

Open a terminal in the folder containing `loglens.py`. If you still need the project files or want help finding that folder, follow the [installation guide](docs/INSTALL.md).

Run this command to count the error records in the sample log.

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

## Choose which records to count

Use `--file` on every run to select the CSV. Add `--level` to count only records marked `INFO`, `WARN`, or `ERROR`. To count every record, leave out the filter.

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

To look up the available options in your terminal, run:

```bash
python loglens.py --help
```

## Input file requirements

For your own log, replace `data/sample_logs.csv` with the path to your file. Check that its first row contains the column names `timestamp`, `level`, and `message`, spelled exactly as shown. Use uppercase values in the `level` column.

## Troubleshooting and support

If the sample command fails, start with the [troubleshooting steps](docs/INSTALL.md#troubleshooting). When asking for help, include the command and error message. Remove private details before sharing either one.
