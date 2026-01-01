# Policy Bazar Insurance Automation

Java/TestNG UI automation suite for PolicyBazaar journeys (travel, car, and health insurance) with Selenium 4, ExtentReports, and data-driven coverage via Excel.

## Stack

- Java + Maven + TestNG
- Selenium 4.33.0 (Chrome and Edge; remote Grid supported)
- Apache POI for Excel-driven data
- Log4j2 logging, ExtentReports HTML reporting

## Project Layout

- Tests: [src/test/java/testCases](src/test/java/testCases)
- Page objects: [src/test/java/pageObjects](src/test/java/pageObjects)
- Test base and setup: [src/test/java/testBase/BaseClass.java](src/test/java/testBase/BaseClass.java)
- Utilities (reports, Excel, data providers): [src/test/java/utilities](src/test/java/utilities)
- Suite file: [testng.xml](testng.xml)
- Config: [src/test/resources/config.properties](src/test/resources/config.properties)
- Test data (Excel): [testData](testData)
- Reports: [reports](reports) (Extent HTML)
- Screenshots: [screenshots](screenshots) (captured on failures)
- Logs: [logs](logs)

## Test Coverage

- TSC001 Student Travel Insurance: validates travel flow with data-driven country/dates/traveler ages and sorts plans. See [src/test/java/testCases/TSC001_Student_Travel_Insurance.java](src/test/java/testCases/TSC001_Student_Travel_Insurance.java).
- TSC002 Car Insurance Quote: selects city, car details, and verifies invalid mobile error handling. See [src/test/java/testCases/TSC002_Car_Insurance_Quote.java](src/test/java/testCases/TSC002_Car_Insurance_Quote.java).
- TSC003 Health Insurance Menu: hovers insurance menus and validates navigation clickability. See [src/test/java/testCases/TSC003_Health_Insurance_Menu.java](src/test/java/testCases/TSC003_Health_Insurance_Menu.java).

## Prerequisites

- Java 17+ (ensure `java -version` shows 17 or newer)
- Maven 3.9+
- Chrome or Edge installed
- For local browsers, place matching ChromeDriver/EdgeDriver on PATH (or in the working directory). Selenium 4 can work with bundled drivers when available; pin a driver manually if versions drift.
- For remote runs, reachable Selenium Grid hub (default URL in BaseClass: http://192.168.1.8:4444/wd/hub).

## Configuration

Edit [src/test/resources/config.properties](src/test/resources/config.properties):

- `execution_env=local` (use `remote` for Grid)
- `appurl` base URL

TestNG parameters (`os`, `browser`) are defined in [testng.xml](testng.xml). Browsers accepted in code: `chrome`, `edge`.

## Test Data

Excel files under [testData](testData):

- Travel: `PolicyBazar_TravelInsuranceData.xlsx` (Sheet1)
- Car: `PolicyBazar_CarInsuranceData.xlsx` (Sheet1)

Data is pulled via [src/test/java/utilities/DataProviders.java](src/test/java/utilities/DataProviders.java) and [src/test/java/utilities/ExcelUtility.java](src/test/java/utilities/ExcelUtility.java).

## How to Run

Local (default env):

```
mvn test
```

Run with a different browser or OS label (picked up by BaseClass):

```
mvn test -Dos=Windows -Dbrowser=edge
```

Remote Grid (set `execution_env=remote` and ensure hub URL in BaseClass is reachable):

```
mvn test -Dos=Windows -Dbrowser=chrome
```

Windows helper script [run.bat](run.bat) is included; update its path to your workspace before use.

## Reports and Artifacts

- Extent HTML reports: [reports](reports) (auto-open after suite completes)
- TestNG output: [test-output](test-output)
- Screenshots on failures: [screenshots](screenshots)
- Logs: [logs](logs)

## Troubleshooting

- Driver mismatch: install a driver matching your browser version and ensure it is on PATH.
- Slow UI loads: adjust waits in [src/test/java/testBase/BaseClass.java](src/test/java/testBase/BaseClass.java) or relevant page objects.
- Remote run issues: verify Grid hub URL and that ports are reachable from the test host.

## Notes

- Suite execution is orchestrated via [testng.xml](testng.xml) referenced by Maven Surefire in [pom.xml](pom.xml).
- ExtentReports listener is wired in [testng.xml](testng.xml) and implemented in [src/test/java/utilities/ExtentReportManager.java](src/test/java/utilities/ExtentReportManager.java).
