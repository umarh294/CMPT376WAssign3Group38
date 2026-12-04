# Set up and run LogLens

This guide walks computing students and new technical interns through a first run using the sample CSV included with LogLens.

## Before you start

You need a terminal and Python 3.10 or newer. There are no extra packages to install. The examples use `python`. If your computer uses `python3` or `py` to start Python 3.10 or newer, use that command instead.

## 1. Get the project files

On the repository's main GitHub page, select **Code** and then **Download ZIP**. Extract the ZIP before continuing. If you already have a local copy of the repository, open that copy.

## 2. Open a terminal in the repository root

In the extracted project, find the folder that contains both `loglens.py` and the `data` folder. This is the repository root. Open your terminal here. From this folder, the path to the [sample CSV](../data/sample_logs.csv) is `data/sample_logs.csv`.

## 3. Count records by level

Start with the sample file so you know what result to expect. The required `--file` argument selects the CSV. The optional `--level ERROR` filter counts only error records.

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

Now leave out `--level` to count all six records in the same file.

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

For a list of command-line options, run:

```bash
python loglens.py --help
```

## CSV requirements

To use your own CSV, give its path after `--file`. If you use a relative path, start from the folder where you run the command. Check that the file has the exact headers `timestamp`, `level`, and `message`. The supported levels are `INFO`, `WARN`, and `ERROR`.

## Troubleshooting

- **Python command not found.** Check that Python 3.10 or newer is installed and that you used the launcher available on your computer.
- **File not found.** If Python cannot find `loglens.py`, open your terminal in the repository root. If LogLens cannot find the CSV, check the spelling and location of the file named after `--file`.
- **CSV rejected or unexpected count.** Compare your headers with those in the sample CSV. For a filtered count, check the spelling and capitalization of the level in both the file and your command.

When reporting a problem, include the command you ran and the error message. If you share sample data, include only the rows needed to show the problem and remove private information before posting.
