# Fresh News 2.0

RPA solution developed as part of the Fresh News 2.0 technical assessment by Thoughtful Automation. The robot collects news articles from [Associated Press](https://apnews.com/) based on configurable search criteria and generates an Excel report with article metadata, images, and text analysis.

## Technical Assessment

The original challenge requirements are documented in [ASSESSMENT.md](ASSESSMENT.md).

## Dev Stack

* [Python 3.10](https://www.python.org/downloads/)
* [Robocorp](https://github.com/robocorp/robocorp)
* [RPA Framework](https://rpaframework.org/)
* [Selenium](https://www.selenium.dev/)
* [RCC](https://github.com/robocorp/rcc)

## Features

* Automated news search, filtering, and pagination.
* Configurable search phrase, categories, and time period.
* Extraction of article titles, publication dates, and descriptions.
* Image collection with SHA-1-based filenames.
* Search phrase occurrence counting.
* Monetary amount detection using regular expressions.
* Excel report generation.
* Exception handling, retry mechanisms, and logging.

## Input Parameters

The input parameters are provided through Robocorp Work Items.

Example: [work-items.json](devdata/work-items-in/test_parameters/work-items.json).

```json
[
  {
    "payload": {
      "search_phrase": "Elon Musk",
      "categories": "Stories,Videos",
      "months": 2
    },
    "files": {}
  }
]
```

* `search_phrase`: Phrase used to search for news articles.
* `categories`: Comma-separated list of news categories.
* `months`: Number of calendar months to consider, including the current month. Both `0` and `1` represent the current month only.

## Local Run

Install [RCC](https://github.com/robocorp/rcc#installation) and run:

```shell
rcc run
```

Alternatively, use the Robocorp extension for Visual Studio Code and select the provided Work Item as input.

The Python environment and dependencies are managed through [conda.yaml](conda.yaml).

## Output

The generated artifacts are stored in the `output/` directory:

* `apnews.xlsx`: Excel report containing the collected news data.
* `*.png`: Images associated with the collected articles.
* `geckodriver.log`: Firefox WebDriver execution log.
* `log.html`: Robocorp execution log.

## Notes

* The automation uses Python and Selenium through RPA Framework without relying on Robot Framework syntax.
* News collection is performed through browser automation rather than direct HTTP requests or news APIs.
* Firefox runs in headless mode.
* Retry mechanisms handle common Selenium exceptions, including stale element references and intercepted clicks.
* The project was originally developed in July 2024. Changes to the Associated Press website may require updates to the browser automation logic.

## License

[Apache License 2.0](LICENSE).
