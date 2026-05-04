# Test Automation

This project runs a frontend-only UI test against the chat translator page and writes the results back into an Excel workbook.

## What it does

- Reads test cases from an Excel sheet
- Sends each Singlish input to the web app
- Captures the Sinhala output from the UI
- Writes `Actual output` and `Status` columns back to the workbook

## Requirements

- Python 3.10+ recommended
- Microsoft Excel workbook with test cases
- Playwright for Python
- `openpyxl`

## Installation

Install the Python packages:

```bash
pip install playwright openpyxl
```

Install the browser binaries used by Playwright:

```bash
playwright install
```

## Usage

Run the script from the project folder:

```bash
python test_automation.py
```

By default, the script looks for:

- Excel file: `Assignment 1 - Test cases.xlsx`
- Sheet name: ` Test cases`
- Frontend URL: `https://www.pixelssuite.com/chat-translator`

## Optional Arguments

You can override the defaults with command-line flags:

```bash
python test_automation.py --excel "Assignment 1 - Test cases.xlsx" --sheet " Test cases" --url "https://www.pixelssuite.com/chat-translator" --headless
```

Useful flags:

- `--excel` to choose a different workbook
- `--sheet` to choose a worksheet
- `--url` to change the frontend URL
- `--output` to save results to another file
- `--headless` to run without opening the browser UI
- `--keep-open` to leave the browser open after the run

## Output

The script updates the workbook with:

- `Actual output`
- `Status`

If the expected Sinhala value is present, the status is marked `PASS` or `FAIL`. If no expected value is available, the status is marked `COLLECTED`.

## Notes

- The script can automatically detect common input and expected-output column names.
- If the UI is not the chat translator page, locator detection may need to be adjusted in the script.
- If your workbook is stored in a different location, pass the full path through `--excel`.
