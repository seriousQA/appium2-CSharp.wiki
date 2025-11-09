This page lists design patterns observed in the repository grouped into Structural, Data and Technical categories. Each entry includes a short description, where it's used and a small code snippet to illustrate the pattern.
## Structural Patterns
Patterns that organize relationships between classes/objects. <br/>
### 1) Facade
What: Provides a simplified, high-level API that hides complex subsystems so tests use a single entry point. <br/>
Where: [AppiumMethods.cs](https://github.com/seriousQA/appium2-CSharp/blob/main/AppiumLibrary/AppiumMethods.cs) <br/>
```
// ...existing code...
public static class AppiumMethods
{
    private static AppiumLocalService service;
    private static AndroidDriver<AndroidElement> _driver;
    private static RemoteWebDriver _webDriver;

    public static AppiumLocalService BuildAppiumLocalService()
    {
        // ...existing code...
    }

    public static void SetupAndroidDriverOnEmulator()
    {
        // ...existing code...
    }

    public static void DisposeAndroidDriver()
    {
        // ...existing code...
    }
}
// ...existing code...
```
### 2) Adapter / Wrapper
What: Hides differences between driver implementations (AndroidDriver vs RemoteWebDriver) and exposes a uniform interface to callers. <br/>
Where: [AppiumMethods.cs](https://github.com/seriousQA/appium2-CSharp/blob/main/AppiumLibrary/AppiumMethods.cs) <br/>
```
// ...existing code...
private static IWebDriver GetActiveDriver()
{
    // return WebDriver if set, otherwise AndroidDriver cast to IWebDriver
    return _webDriver ?? (IWebDriver)_driver;
}
// ...existing code...
```
## Data Patterns
Patterns that organize access to and creation of domain/data objects (locators, selectors, etc.). <br/>
### 3) Object Repository (Locator Repository)
What: Centralized storage of UI locators/selectors; decouples tests from locator details. <br/>
Where: [ElementsRepository.cs](https://github.com/seriousQA/appium2-CSharp/blob/main/AppiumLibrary/ElementsRepository.cs) <br/>
```
// ...existing code...
public static class ElementsRepository
{
    public static By btn_digit7() => By.Id("com.android.calculator2:id/digit_7");
    public static By chrome_url_bar() => By.Id("com.android.chrome:id/url_bar");
    public static By Geoplotnik_Navlink() => By.XPath("//a[@id='navlink']");
    // ...existing code...
}
```
### 4) Reflection-based Locator Factory / Dynamic Resolver
What: Resolves element locators dynamically at runtime by invoking repository methods by name (factory-like). <br/>
Where: [AppiumMethods.cs](https://github.com/seriousQA/appium2-CSharp/blob/main/AppiumLibrary/AppiumMethods.cs) <br/>
```
// ...existing code...
private static By GetLocatorByName(string elementName)
{
    var repoType = typeof(ElementsRepository);
    var method = repoType.GetMethod(elementName);
    return (By)method.Invoke(null, null);
}

public static void ClickOnElement(string elementName)
{
    var locator = GetLocatorByName(elementName);
    GetActiveDriver().FindElement(locator).Click();
}
// ...existing code...
```
## Technical Patterns
Infrastructure and framework-oriented patterns used for lifecycle, orchestration and tooling. <br/>
### 5) Singleton / Service Locator (shared driver & service)
What: Global/shared instances for Appium service and drivers are stored and managed at project level.
Where: [AppiumMethods.cs](https://github.com/seriousQA/appium2-CSharp/blob/main/AppiumLibrary/AppiumMethods.cs) <br/>
```
// ...existing code...
private static AppiumLocalService service;
private static AndroidDriver<AndroidElement> _driver;

public static void DisposeAppiumService()
{
    if (service != null && service.IsRunning) service.Dispose();
    service = null;
}
// ...existing code...
```
### 6) Builder (external builder usage)
What: Uses builder objects (from Appium client lib) to construct Appium service/options before starting a session. <br/>
Where: [AppiumMethods.cs](https://github.com/seriousQA/appium2-CSharp/blob/main/AppiumLibrary/AppiumMethods.cs) <br/>
```
// ...existing code...
public static AppiumLocalService BuildAppiumLocalService()
{
    var builder = new AppiumServiceBuilder()
        .UsingAnyFreePort()
        .WithArgument(GeneralOptionList.LogLevel, "info");

    service = builder.Build();
    service.Start();
    return service;
}
// ...existing code...
```
### 7) Test Fixture / Lifecycle (framework usage)
What: Tests use MSTest lifecycle attributes to orchestrate setup/teardown and call the facade methods. <br/>
Where: [MSTestProject/*.cs](https://github.com/seriousQA/appium2-CSharp/tree/main/MSTestProject) <br/>
```
// ...existing code...
[TestClass]
public class EmulatorUnitTest
{
    [TestInitialize]
    public void Setup()
    {
        AppiumMethods.BuildAppiumLocalService();
        AppiumMethods.SetupAndroidDriverOnEmulator();
    }

    [TestCleanup]
    public void TearDown()
    {
        AppiumMethods.DisposeAndroidDriver();
        AppiumMethods.DisposeAppiumService();
    }

    [TestMethod]
    public void Calculator_Addition_Test()
    {
        AppiumMethods.ClickOnElement("btn_digit7");
        // ...existing code...
    }
}
// ...existing code...
```