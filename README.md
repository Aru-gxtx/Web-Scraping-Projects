# Web Scraping Projects

A comprehensive collection of my Scrapy-based web scraping projects. This repository serves as a centralized hub containing all scraping scripts and configurations for various brands and platforms.

[![Python](https://img.shields.io/badge/Python-3.7+-blue.svg)](https://www.python.org/downloads/) [![Scrapy](https://img.shields.io/badge/Scrapy-2.0+-green.svg)](https://scrapy.org/) [![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![GitHub](https://img.shields.io/badge/GitHub-Aru--gxtx-black.svg)](https://github.com/Aru-gxtx)

## 📋 Table of Contents

- [Overview](#overview)
- [Quick Start](#quick-start)
- [Available Projects](#available-projects)
- [Getting Started Guide](#getting-started-guide)
- [Prerequisites](#prerequisites)

## Overview

This collection contains specialized web scraping solutions built with Scrapy, each tailored to extract and process data from different vendor websites. By centralizing these links, you have a single reference point instead of managing multiple scattered repositories.

## Quick Start

1. **Choose a project** from the list below
2. **Clone the repository**: `git clone <repository-url>`
3. **Install Scrapy**: `pip install scrapy`
4. **Run the spider**: `scrapy crawl <spider_name>`

## Available Projects

| Brand           | Repository                                                                                          |
| --------------- | --------------------------------------------------------------------------------------------------- |
| STEELITE        | [Scrapy-Web-Scraping-STEELITE](https://github.com/Aru-gxtx/Scrapy-Web-Scraping-STEELITE)               |
| SAN NENG        | [Scrapy-Web-Scraping-SAN-NENG](https://github.com/Aru-gxtx/Scrapy-Web-Scraping-SAN-NENG)               |
| EDLUND          | [Scrapy-Web-Scraping-EDLUND](https://github.com/Aru-gxtx/Scrapy-Web-Scraping-EDLUND)                   |
| DE BUYER        | [Scrapy-Web-Scraping-DE-BUYER](https://github.com/Aru-gxtx/Scrapy-Web-Scraping-DE-BUYER)               |
| BROGGI          | [Scrapy-Web-Scraping-BROGGI](https://github.com/Aru-gxtx/Scrapy-Web-Scraping-BROGGI)                   |
| PATRA PORCELAIN | [Scrapy-Web-Scraping-PATRA-PORCELAIN](https://github.com/Aru-gxtx/Scrapy-Web-Scraping-PATRA-PORCELAIN) |
| LIBBEY          | [Scrapy-Web-Scraping-LIBBEY](https://github.com/Aru-gxtx/Scrapy-Web-Scraping-LIBBEY)                   |
| ETERNUM         | [Scrapy-Web-Scraping-ETERNUM](https://github.com/Aru-gxtx/Scrapy-Web-Scraping-ETERNUM)                 |
| CCK             | [Scrapy-Web-Scraping-CCK](https://github.com/Aru-gxtx/Scrapy-Web-Scraping-CCK)                         |
| LAMPA           | [Scrapy-Web-Scraping-LAMPA](https://github.com/Aru-gxtx/Scrapy-Web-Scraping-LAMPA)                     |
| KOINU           | [Scrapy-Web-Scraping-KOINU](https://github.com/Aru-gxtx/Scrapy-Web-Scraping-KOINU)                     |
| HATCO           | [Scrapy-Web-Scraping-HATCO](https://github.com/Aru-gxtx/Scrapy-Web-Scraping-HATCO)                     |
| KRAMPOUZ        | [Scrapy-Web-Scraping-KRAMPOUZ](https://github.com/Aru-gxtx/Scrapy-Web-Scraping-KRAMPOUZ)               |
| A-STAR          | [Scrapy-Web-Scraping-A-STAR](https://github.com/Aru-gxtx/Scrapy-Web-Scraping-A-STAR)                   |
| SPAR            | [Scrapy-Web-Scraping-SPAR](https://github.com/Aru-gxtx/Scrapy-Web-Scraping-SPAR)                       |
| Lead Generation | [Scrapy-Web-Scraping-LEAD-GEN](https://github.com/Aru-gxtx/Scrapy-Web-Scraping-LEAD-GEN)               |

## Prerequisites

Before getting started, ensure you have the following installed:

- **Python 3.7 or higher** - [Download](https://www.python.org/downloads/)
- **pip** - Python package manager (included with Python)
- **Git** - Version control system [Download](https://git-scm.com/)

### System Requirements

- Windows, macOS, or Linux
- Minimum 2GB RAM
- Internet connection for web scraping

## Getting Started Guide

### Step 1: Install Python and Git

1. Download Python from [python.org](https://www.python.org/downloads/)
2. Run the installer and check "Add Python to PATH"
3. Verify installation:
   ```bash
   python --version
   git --version
   ```

### Step 2: Clone a Repository

Choose a project from the table above and clone it:

```bash
cd path\to\your\projects
git clone https://github.com/Aru-gxtx/Scrapy-Web-Scraping-PROJECT-NAME.git
cd Scrapy-Web-Scraping-PROJECT-NAME
```

### Step 3: Install Scrapy

```bash
pip install scrapy
```

### Step 4: Install Extra Tools When Needed

Some spiders use extra packages or runtime assets depending on the target site. Install only what the project needs:

- **Scrapy middlewares**: `pip install scrapy-middlewares`
- **Chromium headless**: install the browser stack used by that spider, then run `playwright install chromium` if the project uses Playwright
- **Cookies file**: place the required session file such as `cookies.json` in the project root or the path expected by the spider
- **Captcha solver API**: add the API key or token to the project settings or environment variables used by that spider

### Step 5: Run the Spider

```bash
scrapy crawl spider_name
```

Or to save output to a file:

```bash
scrapy crawl spider_name -o output.json
```

### Step 6: Review Output

Check the generated output file (JSON, CSV, etc.) to verify the scraped data.

## Spider-Specific Setup Guides

### Scrapy Middlewares

If a spider depends on middleware support, install the package and verify the middleware is enabled in that project's settings before running the crawl.

### Chromium Headless

For spiders that need a headless browser, install the browser dependency required by that project and make sure Chromium can run in headless mode on your machine.

### Cookies File

Some spiders require authenticated or persisted sessions. In those cases, save the cookies into a `.json` file and point the spider to that file before starting the crawl.

### Captcha Solver API

If a spider uses a captcha solver, add the API key for that service to the environment or configuration the spider reads from, then confirm the key is available before execution.

## Common Commands

| Command                   | Description                   |
| ------------------------- | ----------------------------- |
| `scrapy crawl <spider>` | Run a specific spider         |
| `scrapy list`           | List all available spiders    |
| `scrapy shell <url>`    | Interactive shell for testing |
| `scrapy bench`          | Run performance benchmark     |

## Tips & Best Practices

- ✅ Always respect `robots.txt` and website terms of service
- ✅ Use appropriate delays between requests (`DOWNLOAD_DELAY`)
- ✅ Set a realistic `USER_AGENT`
- ✅ Test with `scrapy shell` before running full crawls
- ✅ Monitor logs for errors and adjust selectors if site structure changes
- ✅ Store credentials securely, never commit them to repositories

## License

Refer to individual project repositories for specific license information.

---

*For detailed information about each project, visit the respective repository.*
