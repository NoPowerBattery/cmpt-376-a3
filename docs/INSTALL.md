# How to install LogLens

This file provides detailed guidance for installation. 

## Prerequisite

* Python 3.10 or newer

## Installation

###  1. Download

Access the project's [homepage](https://github.com/NoPowerBattery/cmpt-376-a3),  then use either way to download this project to any directory you specify.

#### 1.1 Clone this project

Use this command to clone:

```bash
cd <your_dir>
git clone git@github.com:NoPowerBattery/cmpt-376-a3.git
```

#### 1.2 Download as ZIP file

1. Look for the green button in the top-right corner. 
2. Download this project as a ZIP file and extract it

## **Verify the installation**

Run the following commands to verify your installation:

```bash
cd cmpt-376-a3 # move to the root of the project
python loglens.py --file data/sample_logs.csv --level ERROR
```

You should expect an output:

```console
Records matching ERROR: 2
```

---

You can also try another command.
```bash
python loglens.py --file data/sample_logs.csv
```

Output:

```console
Records matching ALL: 6
```

## Troubleshooting

- **Python command not found**

  If the `python` command isn't found

  1. Try `python3` or `py`, some computers use these two commands to launch python.

  2. To check whether Python is installed, run this command:

     ```bash
     python --version
     ```

- **Unsupported Python version**

  Ensure that you are using Python 3.10 or later.

- **Script file not found**

  Check whether loglens.py exists in the root directory. Then ensure you are running the command from the project root directory.

  To check your current working directory, run:

  ```
  pwd # Bash, PowerShell
  cd # CMD
  ```

If you encounter other issues, refer to the [Troubleshooting](../README.md#Troubleshooting) in the README.
