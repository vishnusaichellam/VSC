# SDET Automation Framework

A Java-based web UI automation testing framework developed using Selenium WebDriver, TestNG and Maven.

This project demonstrates practical automation testing concepts, including Page Object Model (POM), reusable framework components, data-driven testing, browser management, logging, failure screenshots and parallel test execution.

## Technology Stack

| Technology | Version / Purpose |
|---|---|
| Java | JDK 25 |
| Selenium WebDriver | 4.41.0 |
| TestNG | 7.11.0 |
| Maven | Build and dependency management |
| Log4j2 | 2.24.3 – Logging |
| Jackson Databind | 2.20.1 – JSON test-data reading |
| Apache POI | 5.4.1 – Excel test-data reading |

## Framework Features

- **Page Object Model (POM):** Reusable `BasePage` and `LoginPage` components.
- **Centralized Configuration:** Browser and application settings managed through `config.properties` and `ConfigReader`.
- **Multi-Browser Support:** Chrome, Firefox and Microsoft Edge.
- **WebDriver Management:** ThreadLocal WebDriver implementation for parallel execution.
- **Headless Execution:** Option to execute browser tests without displaying the browser window.
- **Explicit Waits:** Reusable synchronization methods through `WaitUtils`.
- **Data-Driven Testing:** Login scenarios using JSON and Excel test data.
- **Password Masking:** Prevents passwords from appearing in clear text in test-data object representations and console output.
- **Logging:** Log4j2 integration for framework execution logs.
- **Failure Screenshots:** Automatic screenshot capture when a test fails.
- **Test Reporting:** TestNG HTML/XML reports integrated with Maven Surefire.
- **Parallel Execution:** Parallel browser tests using TestNG.

## Project Structure

```text
SDET-Automation-Framework/
│
├── config.properties
├── pom.xml
├── testng.xml
├── README.md
├── .gitignore
│
└── src/
    ├── main/
    │   ├── java/com/sdet/
    │   │   ├── config/
    │   │   │   └── ConfigReader.java
    │   │   ├── factory/
    │   │   │   └── DriverFactory.java
    │   │   ├── pages/
    │   │   │   ├── BasePage.java
    │   │   │   └── LoginPage.java
    │   │   └── utils/
    │   │       ├── ScreenshotUtil.java
    │   │       └── WaitUtils.java
    │   │
    │   └── resources/
    │       └── log4j2.xml
    │
    └── test/
        ├── java/
        │   ├── base/
        │   │   └── BaseTest.java
        │   └── com/sdet/
        │       ├── tests/
        │       └── utils/
        │           └── ExcelDataReader.java
        │
        └── resources/
            ├── loginTestData.json
            └── LoginTestData.xlsx
```

## Prerequisites

Before running the framework, ensure that you have:

- JDK 25 installed and configured.
- Maven 3.9 or later installed.
- IntelliJ IDEA or another Java IDE.
- Google Chrome, Mozilla Firefox or Microsoft Edge installed.
- Internet access for Maven dependency resolution and the sample web applications.

Selenium Manager is used to manage browser drivers automatically. A separate WebDriver executable path is not configured in this project.

## Configuration

Open `config.properties` in the project root directory.

Example configuration:

```properties
browser=chrome
url=https://practicetestautomation.com/practice-test-login/
headless=false
```

Supported browser values:

- `chrome`
- `firefox`
- `edge`

Set `headless=true` to execute the selected browser without opening a visible browser window.

## Running the Test Suite

Open a terminal in the project root directory, where `pom.xml` is located.

Run the complete test suite:

```bash
mvn clean test
```

To execute tests without cleaning previous build output:

```bash
mvn test
```

The Maven Surefire plugin uses `testng.xml` to execute the configured TestNG suite.

The suite contains:

1. Framework validation tests covering logging, Excel, JSON, data providers and login scenarios.
2. Parallel browser tests configured to execute methods using three threads.

## Test Execution Results

The latest verified execution produced the following results:

| Test Result | Count |
|---|---:|
| Total Tests | 30 |
| Passed | 30 |
| Failed | 0 |
| Skipped | 0 |

**Build Status: BUILD SUCCESS**

## Reports, Logs and Screenshots

After test execution, the generated reports are available under:

```text
target/surefire-reports/
```

This directory contains TestNG HTML/XML reports and Maven Surefire test reports.

Other generated runtime files include:

- **Logs:** Saved under the configured `logs/` directory.
- **Failure Screenshots:** Saved under the `screenshots/` directory when tests fail.

Generated runtime folders are excluded from Git through `.gitignore`.

## Test Data Management

The framework supports data-driven testing using JSON and Excel files.

**JSON test data:**

```text
src/test/resources/loginTestData.json
```

**Excel test data:**

```text
src/test/resources/LoginTestData.xlsx
```

`JsonDataReader` and `ExcelDataReader` handle test-data reading for the TestNG data providers.

Password values are masked in the test-data object representations and console output.

## Project Scope

This is a learning and portfolio project demonstrating practical automation testing concepts suitable for junior Automation Tester and junior SDET roles.

The sample tests target publicly accessible practice websites. Test results may vary depending on external website availability, browser updates and environmental conditions.

## Author

**Vishnu Sai Chelam**

GitHub: https://github.com/vishnusaichellam
