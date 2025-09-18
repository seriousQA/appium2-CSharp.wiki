## Summary
The architecture separates automation logic (AppiumLibrary) from test implementation (MSTestProject), promoting reusability and maintainability. The use of MSTest and Allure ensures robust test execution and reporting, while the modular structure supports easy extension for additional platforms or test scenarios.

## Project Architecture

The appium2-CSharp project is organized into a modular structure to facilitate automated UI testing for Android applications using Appium and MSTest. The solution consists of two main components:

### 1. AppiumLibrary

Location: AppiumLibrary

Purpose: Encapsulates core Appium automation logic and reusable methods for interacting with Android emulators and applications.

**Key Files:**

`AppiumMethods.cs`: Contains static methods for starting emulators, building Appium services, setting up drivers, activating/terminating apps, interacting with UI elements, taking screenshots, and cleaning up resources.

`ElementsRepository.cs`: Manages element locators and repository for UI automation.

`AppiumLibrary.csproj`: Project file for building the library.

**Output:** Compiles to `AppiumLibrary.dll`, which is referenced by test projects.

### 2. MSTestProject

Location: MSTestProject

Purpose: Implements test cases using MSTest framework, leveraging the AppiumLibrary for automation.

**Key Files:**

`EmulatorUnitTest.cs`: Example test class that demonstrates setup, execution, and teardown of automated tests on an Android emulator.

`UnitTest.cs`, `WebTestSet.cs`: Additional test classes for various scenarios.

`MSTestProject.csproj`: Project file for the test suite.

**Test Results:** Output stored in TestResults, including Allure reports for enhanced test reporting.

### 3. Test Reporting

**Allure Integration:** Test results are processed and visualized using Allure, with reports available in allure-report.

### 4. Solution File
`appium-CSharp.sln`: Solution file that ties together the library and test projects for unified development and execution.

### 5. Build Artifacts
`bin/` and `obj/` folders: Contain compiled binaries, intermediate files, and build outputs for both projects.