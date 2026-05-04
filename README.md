# Singlish to Sinhala Translator - Test Automation

**Student ID:** IT23280892

## Overview
This project contains an automated UI testing script built with Python and [Playwright](https://playwright.dev/python/). It is designed to test a Singlish-to-Sinhala translation frontend application (default: `https://www.pixelssuite.com/chat-translator`).

The script reads test input data from an Excel workbook, enters the Singlish text into the web application, captures the translated Sinhala output, compares it with the expected output, and writes the `Actual Output` and `Status` (PASS/FAIL) directly back into the Excel file.

## Prerequisites
* Python 3.8 or higher

## Installation

1. **Install required Python packages:**
   You will need `playwright` for browser automation and `openpyxl` for interacting with Excel files.
   ```bash
   pip install playwright openpyxl
   ```

2. **Install Playwright browsers:**
   Download the necessary Chromium browser binaries for Playwright.
   ```bash
   playwright install chromium
   ```

## Usage

You can run the script using its default configuration, which expects a file named `Assignment 1 - Test cases.xlsx` in the script directory:

```bash
python test_automation.py
```

### Command-Line Arguments
The script is highly customizable. Here are the most useful command-line arguments you can provide:

* `--excel`: Path to the input Excel file.
* `--sheet`: The name of the Excel sheet to use (default: `Test cases`).
* `--url`: The target frontend URL to test against.
* `--headless`: Run the browser in headless mode (no UI is shown). This is faster and great for CI/CD environments.
* `--output`: Path to save the updated Excel file. If omitted, the script will overwrite the input file.
* `--keep-open`: Keeps the browser open after tests finish (useful for debugging if tests are failing).
* `--timeout-ms`: Change the maximum time to wait for page elements (default: `60000` ms).
* `--retries`: Number of times to poll for the output text to appear (default: `8`).

**Example with arguments:**
```bash
python test_automation.py --headless --excel "data.xlsx" --output "results.xlsx" --keep-open
```

## Excel File Structure
The automation tool intelligently scans your Excel sheet to find the appropriate columns. 
* **Input Column:** Should be named something like `Singlish`, `Input`, or `Test Input`.
* **Expected Column:** Should be named `Sinhala`, `Expected Output`, or `Expected`.

*Note: The script will automatically create the **Actual Output** and **Status** columns if it does not find them in your sheet.*

## Troubleshooting
* **UI Errors / Elements not found:** The application might be loading slowly. You can adjust the retry wait or timeouts using `--retry-wait-ms 2000` or `--timeout-ms 120000`.