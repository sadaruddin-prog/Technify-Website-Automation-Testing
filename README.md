@"
# Technify Website Automation Testing

## Project Overview
Browser automation framework using Python, Playwright and Pytest.

## Technologies
- Python 3.14
- Playwright
- Pytest
- Chromium
- Git and GitHub

## Test Results
- Total Tests: 2
- Passed: 2
- Failed: 0

## Run Tests
pytest -v

## Generate HTML Report
pytest -v --html=report.html --self-contained-html

## Current Coverage
- Chromium browser launch
- Example Domain title validation
- Project setup verification

## Important Note
Technify production website has not yet been tested.
Current tests verify the automation framework only.
"@ | Set-Content -Path "C:\Technify-Automation\README.md"
