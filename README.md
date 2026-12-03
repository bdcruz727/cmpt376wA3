# LogLens

LogLens is a locally run command-line script that counts the number of records in a CSV log file. It is designed to be used by computing students and interns with an understanding of CSV log files as well as using the terminal.

## Capabilities

LogLens:
- Reads your CSV log files and count log entries, either in total or filtered by log level
- Runs locally on your device

LogLens does not:
- Store, upload, or transmit any of your data outside of your device
- Rewrite or fix errors in your log files
- Analyze and provide feedback on errors

## System Requirements

Python 3.10 or newer is required. To check if Python is installed or which version you have installed, type `python --version` in your terminal.

>[!NOTE]
>On some devices, `python` may be replaced by `py` or `python3`. For all examples in this document, `python` will be used, however please check which is compatible with your device.

## Using LogLens
This document provides information about LogLens' function and use cases, for more detailed installation information, please navigate to our [install guide](docs/INSTALL.md).

**Quick Start Guide**:
1. Navigate to the root directory of LogLens
```bash
cd root/directory/location
```
3. Run LogLens on the sample file:
```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```
3. Check your result, the program should output the following:
```bash
Records matching ERROR: 2
```




Run the following command after you have found the correct folder:

`loglens --input mylog.csv --severity error`

The software scans your log, fixes mistakes, and shows you what went wrong. You will see a number once it is finished. You can also run it on real production files without worrying about any side effects.

## Input format

The input should be a CSV file. Log files tend to have fields describing the time and what happened, but LogLens is flexible and will work with whatever columns your monitoring system uses. A small example is included somewhere in this repository.

## Questions

If something doesn't work, just contact the developers or create an issue. Make sure you describe the problem so somebody can help. This is a basic tool, so the instructions should be pretty obvious.
