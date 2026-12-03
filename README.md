# LogLens

LogLens is a locally run **command-line script** that counts the number of records in a **CSV log file**. It is designed to be used by computing students and interns with an understanding of CSV log files as well as using the terminal.

## Contents

- [Capabilities](#capabilities)
- [System Requirements](#system-requirements)
- [Input format](#input-format)
- [Using LogLens](#using-loglens)
- [Getting help](#getting-help)

## Capabilities

LogLens:
- Reads your CSV log files and count records, either in total or filtered by log level
- Runs locally on your device

LogLens does not:
- Store, upload, or transmit any of your data outside of your device
- Rewrite or fix errors in your log files
- Analyze and provide feedback on errors

## System Requirements

Python 3.10 or newer is required. To check if Python is installed or which version you have installed, type `python --version` in your terminal.

>[!NOTE]
>On some devices, `python` may be replaced by `py` or `python3`. For all examples in this document, `python` will be used, however please check which is compatible with your device.

## Input File format
LogLens **ONLY** works with **CSV** files.

Your CSV must have a header row with these exact column names: `timestamp`, `level`, and `message`. The `level` values must be `INFO`, `WARN`, or `ERROR`. See the [data/sample_logs.csv](data/sample_logs.csv) for a working example.

## Using LogLens
This document provides information about how to use LogLens, required file formats and different filter options. For more detailed installation and troubleshooting information, please navigate to our [install guide](docs/INSTALL.md).

Download the ZIP file from the code tab of this repository and extract it. Note the location of the extracted folder.

### Quick Start Guide:
1. Navigate to the root directory of LogLens
```bash
cd root/directory/location
```
Replace the text after "cd" with the location of your LogLens folder.

2. Run LogLens on the sample file:
```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```
3. Check your result, the program should output the following:
```bash
Records matching ERROR: 2
```
### Running LogLens on your own files:

**Example:**

```bash
python loglens.py --file <INSERT CSV FILE LOCATION HERE> <CHOSEN LOG LEVEL>
```
Replace the placeholder with your file directory, with your chosen log level following it. Log level options are listed below.
### Options:

| Option | Required | Description |
|---|---|---|
| `--file` | Yes | Path to the CSV log file |
| `--level` | No | Count only `INFO`, `WARN`, or `ERROR` records. If omitted, all records are counted |

**Example:** Counting ALL records in a CSV:
```bash
python loglens.py --file data/sample_logs.csv
```
Expected Output:
```text
Records matching ALL: 6
```

To list all options, run `python loglens.py --help`.

LogLens only reads your file. It does not modify, repair, or analyze it, and it does not send your data anywhere.

## Getting help

If something doesn't work, create an issue in the repository. Please include the command you ran, your Python version, and the output or error you saw. Don't post private or sensitive log data publicly. Describe the problem and include a small, sanitized example instead.
