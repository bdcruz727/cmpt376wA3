# LogLens

LogLens is a locally run **command-line script** that counts the number of records in a **CSV log file**. It is designed for computing students and technical interns with familiarity working with CSV log files and Command-Line Interfaces (Terminals).

## Contents

- [Capabilities](#capabilities)
- [System Requirements](#system-requirements)
- [Input File Format](#input-file-format)
- [Using LogLens](#using-loglens)
    - [Quick Start Guide](#quick-start-guide)
    - [Running Your Files](#running-your-files)
        - [Options](#options)
- [Getting Help](#getting-help)

## Capabilities

LogLens:
- Reads your CSV log files and count records, either in total or filtered by log level
- Runs locally on your device

LogLens does not:
- Store, upload, or transmit any of your data outside of your device
- Rewrite or fix errors in your log files
- Analyze and provide feedback on errors

## System Requirements

LogLens requires **Python 3.10 or newer**. To check if Python is installed, or which version you have installed, open a terminal and run:
```bash 
python --version 
```

>[!NOTE]
>This document uses `python` to execute python commands; however, your machine may use `python3` or `py` instead.

## Input File Format
LogLens operates with **CSV** files.

Your CSV must have column headers with these **exact** column names: `timestamp`, `level`, and `message`.

 The `level` values must be `INFO`, `WARN`, or `ERROR`. See the [sample data file](data/sample_logs.csv) for a valid example.

## Using LogLens
This section provides information about how to use LogLens, required file formats and different filter options. For more detailed installation and troubleshooting information, please navigate to our [Installation Guide](docs/INSTALL.md).

Download the ZIP file from the code tab of this repository and extract it. Note the location of the extracted folder.

### Quick Start Guide:
1. Navigate to the repository root directory of LogLens
```bash
cd root/directory/location
```
Replace the text after "cd" with the location of your LogLens folder.

2. Run LogLens on the sample file:
```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```
3. Expected output:
```text
Records matching ERROR: 2
```
### Running Your Files

As mentioned before, your log files must be **CSV** files with column headers `timestamp`, `level`, and `message`.

Running LogLens on your files will take the form:
```bash
python loglens.py --file <path> --level <level>
```
where `<path>` is the filepath of your log file **relative** to the repository root, and `level` is your chosen log level to filter. 

Please note that the `--file` argument is mandatory, but `level` is optional. For more information, please see [Options](#options).

**Example:** To run LogLens on a log file named `mylog.csv` located inside the repository's `data` folder, filtering by `ERROR` logs:
```bash
python loglens.py --file data/mylog.csv --level ERROR
```

#### Options:

| Option | Required | Values | Description |
|---|---|---|---|
| `--file`| Yes | A valid path to a valid CSV file | Path to the CSV log file relative to the repository root |
| `--level`| No | `INFO`, `WARN`, or `ERROR` | Count only `INFO`, `WARN`, or `ERROR` records. If omitted, all records are counted |

**Example:** To count all records in the provided sample CSV file:
```bash
python loglens.py --file data/sample_logs.csv
```
Expected output:
```text
Records matching ALL: 6
```

To see valid command-line options, run: 
```bash
python loglens.py --help.
```
**Note:** LogLens only reads data from your file. It does not modify, repair, or analyze it, and it does not send your data to other machines.

## Getting Help

If you run into an unexpected result, please consult the [install guide](docs/INSTALL.md#troubleshooting) for troubleshooting advice. If the issue persists, please add an issue on this GitHub repository. Please include the command you ran, your Python version, and the output or error you saw. Don't post private or sensitive log data publicly. Describe the problem and include a small, sanitized example instead.
