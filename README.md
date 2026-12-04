# LogLens - find all your log problems fast

LogLens is a local, command-line Python script for counting records in a CSV log file. It can count records with a specific log level. It is useful for developers and IT staff to quickly check a log file.

## Get started

### Prerequisites

- Python 3.10 or newer

### Quick start

Choose a directory on your computer to clone this project. Then execute the following commands to install and test the program.

```bash
git clone git@github.com:NoPowerBattery/cmpt-376-a3.git
cd cmpt-376-a3
python loglens.py --file data/sample_logs.csv --level ERROR
```

If the script runs normally, you should expect an output:

```console
Records matching ERROR: 2
```

For detailed installation instructions, see the [installation guide](docs/INSTALL.md).

## Using the program

Use this command to run the script

`python loglens.py --file <path> [--level (INFO | WARN | ERROR)]`

- The script accepts two running options: `--file` and `--level`
  - `--file <path>` **(required)** : Specify the log file you want the scrip to scan.
  - `--level (INFO | WARN | ERROR)` (optional): Specify the log level of the records you want to count. You can only choose one of the three options each time. The log level argument must be in **uppercase**. If omitted, the script counts all the records in the file.

---

- You should change your working directory to the root of this project before using it.
- On some computers (such as Linux), you may have to use `python3` or `py` instead of `python` to launch Python.

---

Example of omitting the optional level:

```console
$ python loglens.py --file data/sample_logs.csv
Records matching ALL: 6
```

---

To see valid command-line options:

```bash
python loglens.py --help
```

## Input format

- The input should be a CSV file.
- The file should contain column headers named exactly `timestamp`, `level`, and `message`.

## Troubleshooting

The script may output the following error messages. 

- `file not found`: The input file you specified does not exist.
- `Cannot read file`: The script does not have permission to read the file
- `CSV must contain...`: Your log is missing some of these column names

## **Security and privacy**

The script does not upload any data to the cloud. Everything is handled locally. 

## Still have questions

If you follow the steps but the script does not work, please create a public GitHub issue. Describe your issue (the current behaviour of the scripts), the expected behaviour, the steps to reproduce, and the runtime environment clearly in the issue. Attaching a sanitized, minimal example can help us investigate more efficiently. **Do not upload your original log file.**
