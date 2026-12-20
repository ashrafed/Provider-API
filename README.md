# Provider-API

API test automation suite for the **Provider API**, built with **SHAFT Engine** (Java), organized with the **Page Object Model / service-object pattern** and reported with **Allure**.

> Every section below marked with `TODO` needs your real details. Delete any line that does not match your project.

---

## Table of Contents
- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Design Patterns](#design-patterns)
- [Getting Started](#getting-started)
- [Running the Tests](#running-the-tests)
- [Allure Reporting](#allure-reporting)
- [Test Coverage](#test-coverage)
- [Author](#author)

---

## Overview

This project automates the testing of the **Provider API**. It is a pure API test suite (no UI), designed to be:

- **Maintainable:** each API area lives in its own class, so a change in one endpoint is fixed in one place.
- **Readable:** tests describe business scenarios, while the request details are hidden in the object layer.
- **Reportable:** every request and response is attached to a detailed Allure report.

TODO: add 1-2 sentences about what the Provider API does (for example: manages providers, services, bookings...).

## Tech Stack

| Tool | Purpose |
|------|---------|
| Java | Programming language |
| [SHAFT Engine](https://shafthq.github.io/) | Test automation engine (API actions, assertions, reporting) |
| TestNG | Test runner |
| Maven | Build and dependency management |
| Allure Report | Test reporting |
| TODO: JSON schema validation / data files | Add only what you really use |

## Project Structure

Screenshot of the structure as it appears in the IDE:

![Project structure](docs/project-structure.png)

TODO: replace the tree below with your real folders (you can generate it with `tree /F` on Windows).

```text
Provider-API
├── pom.xml
├── src
│   ├── main
│   │   └── java
│   │       └── ...            # API objects / request layer
│   └── test
│       ├── java
│       │   └── ...            # test classes
│       └── resources
│           └── ...            # test data, schemas, properties
└── README.md
```

## Design Patterns

- **Page Object Model (adapted for APIs):** each API area (for example, Authentication or Providers) has its own class that holds the endpoints, request building and response parsing. Tests only call these methods.
- **TODO: Builder pattern:** if you build request bodies with builders, keep this line, otherwise delete it.
- **TODO: Data-driven testing:** if test data comes from JSON or Excel files, keep this line, otherwise delete it.
- **Separation of concerns:** test logic, request layer and test data live in separate places.

## Getting Started

### Prerequisites
- JDK (TODO: your version, for example 17 or 21)
- Maven 3.9+
- Git
- (Optional) [Allure commandline](https://allurereport.org/docs/install/) to open reports locally

### Installation
```bash
git clone https://github.com/ashrafed/Provider-API.git
cd Provider-API
mvn clean install -DskipTests
```

TODO: mention any base URL, token or environment variable the tests need. Never commit real passwords or API keys.

## Running the Tests

Run the full suite:
```bash
mvn clean test
```

Run a single class:
```bash
mvn clean test -Dtest=YourTestClassName
```

## Allure Reporting

After a run, SHAFT writes the results to the `allure-results` folder. To open the report:
```bash
allure serve allure-results
```

TODO: add a screenshot of your Allure report here:

![Allure report](docs/allure-report.png)

## Test Coverage

TODO: list the areas you really cover, for example:

- Authentication
- Create / read / update / delete providers
- Negative scenarios (invalid data, missing fields, unauthorized)
- Response schema validation

## Author

**Ashraf Ali**, Senior Test Automation Engineer
LinkedIn: TODO (add your profile link)
