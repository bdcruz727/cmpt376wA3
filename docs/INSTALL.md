# LogLens: Installation and Usage Guide

This document will help you with installing, setting up, and testing LogLens. These instructions are tailored for computing students and new technical interns with basic familiarity working with CSV files and Command-Line Interfaces (Terminals).

You may encounter various issues during installation. If this is the case, please refer to the [Troubleshooting](#troubleshooting) section, located at the end of this document.

To learn about LogLens features, capabilities, and command-line options, please see **[README.md](../README.md)**.

## Contents
* [Prerequisites](#prerequisites)
* [Obtaining the Files](#obtaining-the-files)
* [Before You Run](#before-you-run)
* [Testing Your Setup](#testing-your-setup)
* [Running Your Files](#running-your-files)
* [Troubleshooting](#troubleshooting)

## Prerequisites
To use LogLens, you will need:
* **Python 3.10**, or newer. You may download the latest version of Python on the official [Python Download](https://www.python.org/downloads/) page. LogLens only uses the Python standard library. No additional packages are needed.

* A **CSV** file containing logs from your computer that LogLens will read. The CSV **MUST** have column headers named exactly `timestamp`, `level`, and `message`. A sample data csv file has been provided, and is located at [`data/sample_logs.csv`](../data/sample_logs.csv).

> [!NOTE]
> For Python commands, this document will use `python` to execute prompts. Your computer may use `python3` or `py` instead.

To check your current Python version, open a terminal and run:

```bash
python --version
```

An internet connection is **not** required to run LogLens; LogLens runs locally on your machine, and does not upload or transmit your data.

## Obtaining the Files

1. Open the [repository page](https://github.com/bdcruz727/cmpt376wA3/tree/main) for LogLens on GitHub

2. Click the green button labelled "Code" located at the top of the page, which will open a dropdown

3. From the dropdown, click "Download ZIP" to download the ZIP file

4. Locate the ZIP file, usually in your downloads folder, and extract it, if necessary

## Before You Run
It is important that you run commands from the **repository root**. This is the location of the folder you just downloaded and extracted.

Open your terminal, and navigate to the repository root folder, which should contain `loglens.py`.

**Example:** If the root folder is named `LogLens` and is located in the `Downloads` folder:

```bash
cd ~/Downloads/LogLens (replace with the location of your folder)
```

To verify that you are in the right location, in your terminal, run:
```bash
ls
```
or the equivalent command for your system.

You should see a file named `loglens.py`.

## Testing Your Setup

You will use the provided `data/sample_logs.csv` file to verify that everything is in order.

Open your terminal, if you haven't already, and ensure that you are in the correct **repository root** folder. If you aren't sure if you're in the right location, please see [Before You Run](#before-you-run).

Run the following command:
```bash
python loglens.py --file data/sample_logs.csv
```

You should see:
```text
Records matching ALL: 6
```

LogLens also accepts certain options. `--level` filters records by log level (e.g. ERROR):

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

You should see:

```text
Records matching ERROR: 2
```

For all valid command-line options, see the [README](../README.md).

If you see something different than expected, see [Troubleshooting](#troubleshooting).

## Running Your Files
As mentioned before, your log files must be **CSV** files with column headers `timestamp`, `level`, and `message`.

Running LogLens on your files will take the form:
```bash
python loglens.py --file <path>
```
where `<path>` is the filepath of your log file **relative** to the repository root. Please note that the `--file` argument is mandatory.

**Example:** To run LogLens on a log file named `mylog.csv` located inside the repository's `data` folder:
```bash
python loglens.py --file data/mylog.csv
```

## Troubleshooting

<details>
<summary><strong>I am having trouble executing Python commands</strong></summary>

Try using `python3` or `py` instead of `python`.

If neither works, Python may not be installed. Download it from [python.org](https://www.python.org/downloads/).

If `python --version` shows a version older than 3.10, install a newer version, as LogLens requires Python 3.10 or newer.
</details>

<details>
<summary><strong>I am seeing a "file not found" error when running LogLens</strong></summary>

LogLens could not find a file at the given path. Please ensure that:
* You are running the commands from the root folder (See [Before You Run](#before-you-run))
* The path you have given is relative to the root, and a file with that name actually exists at that location
    * Double check file/folder names and extensions for capitalization, typos, etc.
    * Use quotes around paths that contain spaces, e.g. `"data/my log file.csv"`
* For files outside of the root folder, try using an *absolute* path, e.g. `/path/to/your/mylog.csv`.
</details>

<details>
<summary><strong>LogLens is not accepting my CSV file</strong></summary>

LogLens requires that your CSV file contains the column header names `timestamp`, `level`, and `message`. Please ensure that your CSV file has headers that exactly match.
</details>

<details>
<summary><strong>My issue is not listed here</strong></summary>

If problems still persist, feel free to open a [GitHub Issue](https://github.com/bdcruz727/cmpt376wA3/issues) on our repository. 
In the issue, please provide a detailed description of your problem, any error messages, as well as a minimal example. Remove or replace any personal information (such as usernames and file names). Do **not** upload any log or CSV files. Our development team will be happy to assist you!
</details>


     