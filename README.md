# HTTP Header Scanner

> Python CLI for reviewing HTTP response headers and learning web security fundamentals.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white) ![Scope](https://img.shields.io/badge/Scope-Authorized%20Testing-0E7490)

## Overview

A lightweight educational tool that retrieves HTTP response headers, prints their values, and checks whether selected security headers are present. It is useful for reviewing applications you own or have explicit permission to assess.

## What it checks

| Header | Purpose |
|---|---|
| Strict-Transport-Security | HTTPS enforcement |
| Content-Security-Policy | Browser content restrictions |
| X-Content-Type-Options | MIME type sniffing protection |
| X-Frame-Options | Frame embedding restrictions |
| X-XSS-Protection | Legacy browser header; not a modern security requirement |

## Getting started

```bash
git clone https://github.com/pssecurity1233/http-header-scanner.git
cd http-header-scanner/http-header-scanner
python -m pip install -r requirements.txt
python main.py --help
```

The CLI accepts one URL and prints its findings to the terminal.

## Repository structure

- [main.py](http-header-scanner/main.py): command-line entry point
- [scanner.py](http-header-scanner/scanner.py): header inspection
- [requirements.txt](http-header-scanner/requirements.txt): Python dependency
- [test_scanner.py](http-header-scanner/test_scanner.py): test file

## Limitations

Header presence alone does not establish that an application is secure. Values, context and browser behavior require manual review. The current CLI does not provide a complete vulnerability assessment or structured export.

## Author

[Prathamesh Shelar](https://github.com/pssecurity1233) | Cybersecurity and application security research

## Contribute

**First task** · Improve documentation about deprecated browser headers or add examples using fictional response data.

[Check existing issues](https://github.com/pssecurity1233/http-header-scanner/issues) before opening a report. Include the environment, steps to reproduce, expected result and observed result. Omit credentials, personal records and confidential findings.

For a pull request, use a focused branch, describe the change and include the checks you ran. Keep unrelated formatting changes separate.
