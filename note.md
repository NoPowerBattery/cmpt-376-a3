## Template

#### Num

- **Location:**
- **Quotation:**
- **Identified Problem:**

## Problem

### README.md

#### 1

- **Location:** Requirements and things
- **Identified Problem:** Too much unnecessary text

#### 2

- **Location:** First paragraph
- **Identified Problem:** The sentences are in a confusing order.

#### 3

- **Location:** First paragraph
- **Quotation:** LogLens is a really simple program that tells you what's happening in your logs.
- **Identified Problem:** Vague description. It does not explain what the script does.

#### 4

- **Location:** Get started
- **Quotation:** pip install log-len
- **Identified Problem:** Incorrect. pip is not needed.

#### 5

- **Location:** Get started
- **Quotation:** You probably won't need those instructions.
- **Identified Problem:** The reference to "those instructions" is unclear. Too much unnecessary text.

#### 6

- **Location:** Get started
- **Quotation:** run it by typing `loglens`
- **Identified Problem:** Typing only loglens will not run the script properly.

#### 7

- **Location:** Get started
- **Identified Problem:** Users could be shown how to test with sample_logs.csv.

#### 8

- **Location:** Get started
- **Quotation:** docs/INSTALL.md
- **Identified Problem:** This could be changed to a link.

#### 9

- **Location:** Using the program
- **Quotation:** found the correct folder
- **Identified Problem:** The phrase "correct folder" is unclear. It should refer to the root directory of the repository.

#### 10

- **Location:** Using the program
- **Quotation:** loglens --input mylog.csv --severity error
- **Identified Problem:**
  - mylog.csv is not an existing file.
  - The command is wrong. Use `python loglens.py --file data/sample_logs.csv --level ERROR`
  - Some computers need python3 or py.

#### 11

- **Location:** Get started
- **Quotation:** First, get the project files from GitHub.
- **Identified Problem:**
  - The phrase "project files" is unclear. It should name loglens.py.
  - It does not explain how to get the files. It should say to clone the repository.

#### 12

- **Location:** Using the program
- **Quotation:** The software scans your log, fixes mistakes, and shows you what went wrong. You will see a number once it is finished.
- **Identified Problem:** The description does not match what the script actually does.
  - The script only counts the records in each category in the log file.
  - The script does not fix errors.
  - The script does not show what went wrong in the log.
  - The script displays Records matching ERROR: 2.
  - The script only scans the file passed to it.

#### 13

- **Location:** Using the program
- **Quotation:** without worrying about any side effects.
- **Identified Problem:** Vague description. It should explain why the script has no side effects.

#### 14

- **Location:** Using the program
- **Identified Problem:** List the commands, options, and flags. Explain what each option does and which ones are required or optional.

#### 15

- **Location:** Input format
- **Quotation:** Log files tend to have fields describing the time and what happened, but LogLens is flexible and will work with whatever columns your monitoring system uses.
- **Identified Problem:** Incorrect. The script requires the columns `timestamp`, `level`, and `message`.

#### 16

- **Location:** Input format
- **Quotation:** A small example is included somewhere in this repository.
- **Identified Problem:** State where the example is located.

#### 17

- **Location:** Question
- **Identified Problem:**
  - No contact information is provided.
  - Too much unnecessary text

#### 18

- **Identified Problem:** A troubleshooting section could be added.

#### 19

- **Location:** Using the program
- **Identified Problem:** Examples of running the program and using help could be added.

#### 20

- **Location:** Question
- **Identified Problem:** Advise users not to share private or sensitive log data when contacting the developers or posting an issue. They should describe the problem and include sanitized data.

#### 21

- **Location:** Requirements and things
- **Quotation:** version 3.6 or later
- **Identified Problem:** Incorrect. Python 3.10 or later is required.

#### 22

- **Location:** First paragraph
- **Quotation:** You don't really need to know anything about log files to get started. It finds problems in your files, so you can use it to make decisions about your system. Your data is always 100% secure.
- **Identified Problem:** Exaggerated claims. The log file still needs to meet the format requirements. 100% security cannot be guaranteed.

### INSTALL.md

#### 1

- **Location:** First paragraph
- **Identified Problem:** Too much unnecessary text.

#### 2

- **Location:** Things you need
- **Quotation:** Python 3.8 or newer
- **Identified Problem:** The actual requirement is Python 3.10 or newer.

#### 3

- **Location:** Things you need
- **Quotation:** A network connection so LogLens can upload your files for checking.
- **Identified Problem:** Incorrect. No network connection or file upload is needed.

#### 4

- **Location:** Things you need
- **Identified Problem:** Only list requirements related to installation.

#### 5

- **Location:** Getting the program
- **Quotation:** Get LogLens from the GitHub website.
- **Identified Problem:** The reference is unclear. Tell users to go to this repository or provide its URL.

#### 6

- **Location:** Getting the program
- **Quotation:** Make sure you are in the right place in the terminal, because you will need that later
- **Identified Problem:** The phrase "right place" is vague. Change it to the working directory, or suggest that users choose a directory themselves.

#### 7

- **Identified Problem:** Reorganize Getting the program and Running a check. Add a How to install section with a numbered list of steps and commands.

#### 8

- **Location:** Getting the program
- **Quotation:** pip install loglens
- **Identified Problem:** There is no need to run pip.

#### 9

- **Location:** Running a check
- **Identified Problem:** This belongs in README.md. Replace the section with a simple check using sample_log.csv.

#### 10

- **Location:** Running a check
- **Quotation:** It needs the columns `date`, `severity`, and `details` or the tool might fail.
- **Identified Problem:**
  - This belongs in the input format section of README.md.
  - The column names are wrong. Change them to `timestamp`, `level`, `message`

#### 11

- **Location:** Running a check
- **Quotation:** python loglens.py data/sample_logs.csv
- **Identified Problem:** Replace with `python loglens.py --file data/sample_logs.csv --level ERROR` so the command is consistent.

#### 12

- **Location:** Running a check
- **Quotation:** You can find the example data in the project somewhere.
- **Identified Problem:** Users do not know the repository structure. Give the location of the example and make it a link.

#### 13

- **Location:** Running a check
- **Quotation:** This will print results when the analysis is over.
- **Identified Problem:** Describe the output in detail: `Records matching ERROR: 2`

#### 14

- **Location:** Problems and fixes
- **Quotation:** If you see a "file not found" error, reinstall Python and try again.
- **Identified Problem:** Incorrect. This error means the specified log file does not exist.

#### 15

- **Location:** Problems and fixes
- **Quotation:** If the software complains about the CSV, there might be something wrong with your system.
- **Identified Problem:** Incorrect. This error means the CSV is missing the timestamp, level, or message columns or column names.

#### 16

- **Location:** Problems and fixes
- **Quotation:** If none of this works, open a public GitHub issue and attach your entire original CSV so the team can investigate.
- **Identified Problem:** Advise users to submit a sanitized example instead of the original CSV log.

#### 17

- **Location:** Problem and fixes
- **Quotation:** Please do not waste the maintainers' time with problems caused by skipped steps.
- **Identified Problem:** Unfriendly wording.

#### 18

- **Location:** Running a check
- **Quotation:** For your own files, type `python loglens.py --file /Users/alex/Desktop/system-log.csv --level error`. This will print results when the analysis is over.
- **Identified Problem:**
  - This belongs in the Using the program section of README.md.
  - error should be uppercase: ERROR.

