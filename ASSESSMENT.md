# Fresh News 2.0 — RPA Technical Assessment

## Background

This project was developed in July 2024 as a solution to the Fresh News 2.0 RPA technical assessment by Thoughtful Automation.

The original assessment page is no longer available. The following requirements have been reconstructed from a publicly available [assessment reference](https://github.com/WillyRo93/Challenge_RPA_William_Rodriguez#the-challengue).

## Objective

Develop a robotic process automation solution that collects news articles from a selected news website according to configurable search criteria and generates a structured Excel report.

## News Sources

The assessment allows the selection of one of the following news websites:

- Associated Press
- Al Jazeera
- Reuters
- Gothamist
- Los Angeles Times
- Yahoo News

This implementation uses [Associated Press](https://apnews.com/).

## Input Parameters

| Parameter | Description |
|---|---|
| Search phrase | Phrase used to search for news articles. |
| News category | Category, section, or topic used to filter results, when available. |
| Number of months | Number of calendar months to include in the search. |

The number of months is interpreted as follows:

- 0 or 1: Current month only.
- 2: Current and previous month.
- 3: Current and two previous months.
- N: Current and N − 1 previous months.

## Functional Requirements

1. Open the selected news website.
2. Search for articles using the provided search phrase.
3. Apply the requested category filter when supported.
4. Extract article metadata and associated images.
5. Process all articles within the specified time period.
6. Generate an Excel report containing the collected information.

### Output Fields

| Field | Description |
|---|---|
| Title | Article headline. |
| Date | Publication date. |
| Description | Article description, when available. |
| Picture | Filename of the collected image. |
| Count | Number of occurrences of the search phrase in the headline and description. |
| Money | Boolean indicator of whether a monetary amount appears in the headline or description. |

## Technical Requirements

- Use Python.
- Use Selenium through RPA Framework without Robot Framework syntax.
- Use browser automation rather than direct HTTP requests or news APIs.
- Maintain the source code in a GitHub repository.
- Integrate the automation with Robocorp through GitHub.
- Follow the requested Robocorp organization and robot naming conventions.
- Emphasize code quality, resilience, and software engineering best practices.

## Reference

The assessment requirements were reconstructed from the challenge description preserved in the following repository:

https://github.com/WillyRo93/Challenge_RPA_William_Rodriguez

This document is a reconstructed specification, not an official copy of the original assessment.
