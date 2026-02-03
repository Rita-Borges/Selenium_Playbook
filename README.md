# Selenium with C#
## Test Automation Playbook

**Selenium Version:** 4.x  
**Target Framework:** .NET 8.0+  
**Level:** Beginner to Advanced

---

## 📋 Table of Contents

1. [Introduction & Setup](#1-introduction--setup)
2. [Project Structure & Architecture](#2-project-structure--architecture)
3. [WebDriver Fundamentals](#3-webdriver-fundamentals)
4. [Locator Strategies](#4-locator-strategies)
5. [Page Object Model (POM)](#5-page-object-model-pom)
6. [Waits & Synchronization](#6-waits--synchronization)
7. [Advanced Interactions](#7-advanced-interactions)
8. [Test Framework Integration](#8-test-framework-integration)
9. [Data-Driven Testing](#9-data-driven-testing)
10. [Cross-Browser Testing](#10-cross-browser-testing)
11. [Parallel Execution](#11-parallel-execution)
12. [Reporting & Logging](#12-reporting--logging)
13. [CI/CD Integration](#13-cicd-integration)
14. [Best Practices & Patterns](#14-best-practices--patterns)
15. [Troubleshooting Guide](#15-troubleshooting-guide)
16. [Quick Reference](#16-quick-reference)

---

## 1. Introduction & Setup

### 1.1 What is Selenium?

Selenium is an open-source automated testing framework for web applications. It provides:

| Component | Description |
|-----------|-------------|
| **WebDriver** | Browser automation API |
| **Grid** | Distributed test execution |
| **IDE** | Record and playback tool |

### 1.2 Prerequisites

```
✓ Visual Studio 2022 / JetBrains Rider / VS Code
✓ .NET 8.0 SDK or later
✓ Chrome, Firefox, Edge browsers installed
✓ Basic C# knowledge
```

### 1.3 Project Setup

#### Create New Project

```bash
# Create solution
dotnet new sln -n SeleniumAutomation

# Create test project
dotnet new nunit -n SeleniumAutomation.Tests
# OR for xUnit
dotnet new xunit -n SeleniumAutomation.Tests
# OR for MSTest
dotnet new mstest -n SeleniumAutomation.Tests

# Add project to solution
dotnet sln add SeleniumAutomation.Tests/SeleniumAutomation.Tests.csproj

# Navigate to project
cd SeleniumAutomation.Tests
```

#### Install NuGet Packages

```bash
# Core Selenium packages
dotnet add package Selenium.WebDriver
dotnet add package Selenium.Support

# WebDriver managers (auto-download drivers)
dotnet add package WebDriverManager

# Test framework (choose one)
dotnet add package NUnit
dotnet add package NUnit3TestAdapter
dotnet add package Microsoft.NET.Test.Sdk

# Additional utilities
dotnet add package FluentAssertions
dotnet add package ExtentReports
dotnet add package Bogus  # Fake data generation
dotnet add package DotNetEnv  # Environment variables
```

#### Project File (.csproj)

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <IsPackable>false</IsPackable>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Selenium.WebDriver" Version="4.18.1" />
    <PackageReference Include="Selenium.Support" Version="4.18.1" />
    <PackageReference Include="WebDriverManager" Version="2.17.1" />
    <PackageReference Include="NUnit" Version="4.0.1" />
    <PackageReference Include="NUnit3TestAdapter" Version="4.5.0" />
    <PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.9.0" />
    <PackageReference Include="FluentAssertions" Version="6.12.0" />
    <PackageReference Include="ExtentReports" Version="5.0.4" />
    <PackageReference Include="Bogus" Version="35.4.0" />
    <PackageReference Include="DotNetEnv" Version="3.0.0" />
  </ItemGroup>

  <ItemGroup>
    <None Update="appsettings.json">
      <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
    </None>
    <None Update="TestData\**\*">
      <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
    </None>
  </ItemGroup>

</Project>
```

### 1.4 Configuration File

```json
// appsettings.json
{
  "TestSettings": {
    "BaseUrl": "https://example.com",
    "Browser": "Chrome",
    "Headless": false,
    "ImplicitWaitSeconds": 10,
    "ExplicitWaitSeconds": 30,
    "PageLoadTimeoutSeconds": 60,
    "ScreenshotOnFailure": true,
    "ScreenshotPath": "Screenshots",
    "ReportPath": "Reports"
  },
  "Credentials": {
    "Username": "",
    "Password": ""
  },
  "Grid": {
    "Enabled": false,
    "HubUrl": "http://localhost:4444/wd/hub"
  }
}
```

---

## 2. Project Structure & Architecture

### 2.1 Recommended Folder Structure

```
SeleniumAutomation/
├── SeleniumAutomation.sln
├── src/
│   └── SeleniumAutomation.Core/
│       ├── Configuration/
│       │   ├── ConfigurationManager.cs
│       │   └── TestSettings.cs
│       ├── Drivers/
│       │   ├── DriverFactory.cs
│       │   └── BrowserType.cs
│       ├── Extensions/
│       │   ├── WebDriverExtensions.cs
│       │   └── WebElementExtensions.cs
│       ├── Helpers/
│       │   ├── WaitHelper.cs
│       │   ├── ScreenshotHelper.cs
│       │   └── JavaScriptHelper.cs
│       ├── Logging/
│       │   └── TestLogger.cs
│       └── Reporting/
│           └── ExtentReportManager.cs
├── tests/
│   └── SeleniumAutomation.Tests/
│       ├── Base/
│       │   ├── TestBase.cs
│       │   └── TestFixtureBase.cs
│       ├── Pages/
│       │   ├── BasePage.cs
│       │   ├── LoginPage.cs
│       │   ├── HomePage.cs
│       │   └── Components/
│       │       ├── HeaderComponent.cs
│       │       └── FooterComponent.cs
│       ├── Tests/
│       │   ├── LoginTests.cs
│       │   ├── HomeTests.cs
│       │   └── E2E/
│       │       └── UserJourneyTests.cs
│       ├── TestData/
│       │   ├── users.json
│       │   └── products.csv
│       ├── Utilities/
│       │   └── DataGenerator.cs
│       ├── appsettings.json
│       └── GlobalUsings.cs
└── README.md
```

### 2.2 Global Usings

```csharp
// GlobalUsings.cs
global using NUnit.Framework;
global using FluentAssertions;
global using OpenQA.Selenium;
global using OpenQA.Selenium.Chrome;
global using OpenQA.Selenium.Firefox;
global using OpenQA.Selenium.Edge;
global using OpenQA.Selenium.Support.UI;
global using OpenQA.Selenium.Interactions;
global using SeleniumExtras.WaitHelpers;
global using WebDriverManager;
global using WebDriverManager.DriverConfigs.Impl;
global using System.Collections.ObjectModel;
```

---

## 3. WebDriver Fundamentals

### 3.1 Driver Factory

```csharp
// Drivers/BrowserType.cs
namespace SeleniumAutomation.Core.Drivers;

public enum BrowserType
{
    Chrome,
    Firefox,
    Edge,
    Safari,
    ChromeHeadless,
    FirefoxHeadless,
    EdgeHeadless
}
```

```csharp
// Drivers/DriverFactory.cs
using OpenQA.Selenium;
using OpenQA.Selenium.Chrome;
using OpenQA.Selenium.Firefox;
using OpenQA.Selenium.Edge;
using OpenQA.Selenium.Remote;
using WebDriverManager;
using WebDriverManager.DriverConfigs.Impl;

namespace SeleniumAutomation.Core.Drivers;

public static class DriverFactory
{
    private static readonly ThreadLocal<IWebDriver> _driver = new();
    
    public static IWebDriver Driver => _driver.Value 
        ?? throw new InvalidOperationException("WebDriver not initialized");
    
    public static IWebDriver CreateDriver(BrowserType browserType, bool headless = false)
    {
        IWebDriver driver = browserType switch
        {
            BrowserType.Chrome => CreateChromeDriver(headless),
            BrowserType.Firefox => CreateFirefoxDriver(headless),
            BrowserType.Edge => CreateEdgeDriver(headless),
            BrowserType.ChromeHeadless => CreateChromeDriver(true),
            BrowserType.FirefoxHeadless => CreateFirefoxDriver(true),
            BrowserType.EdgeHeadless => CreateEdgeDriver(true),
            _ => throw new ArgumentException($"Browser type {browserType} not supported")
        };
        
        _driver.Value = driver;
        return driver;
    }
    
    public static IWebDriver CreateRemoteDriver(string hubUrl, BrowserType browserType)
    {
        var options = browserType switch
        {
            BrowserType.Chrome => new ChromeOptions() as DriverOptions,
            BrowserType.Firefox => new FirefoxOptions(),
            BrowserType.Edge => new EdgeOptions(),
            _ => throw new ArgumentException($"Browser type {browserType} not supported for remote")
        };
        
        var driver = new RemoteWebDriver(new Uri(hubUrl), options);
        _driver.Value = driver;
        return driver;
    }
    
    private static IWebDriver CreateChromeDriver(bool headless)
    {
        new DriverManager().SetUpDriver(new ChromeConfig());
        
        var options = new ChromeOptions();
        
        // Common options
        options.AddArgument("--start-maximized");
        options.AddArgument("--disable-notifications");
        options.AddArgument("--disable-popup-blocking");
        options.AddArgument("--disable-infobars");
        options.AddArgument("--disable-extensions");
        options.AddArgument("--no-sandbox");
        options.AddArgument("--disable-dev-shm-usage");
        options.AddArgument("--disable-gpu");
        options.AddArgument("--ignore-certificate-errors");
        
        // Headless mode
        if (headless)
        {
            options.AddArgument("--headless=new");
            options.AddArgument("--window-size=1920,1080");
        }
        
        // Performance options
        options.AddUserProfilePreference("profile.default_content_setting_values.images", 2); // Disable images
        options.AddUserProfilePreference("profile.managed_default_content_settings.javascript", 1);
        
        // Logging preferences
        options.SetLoggingPreference(LogType.Browser, LogLevel.Warning);
        options.SetLoggingPreference(LogType.Driver, LogLevel.Warning);
        
        var service = ChromeDriverService.CreateDefaultService();
        service.SuppressInitialDiagnosticInformation = true;
        service.HideCommandPromptWindow = true;
        
        return new ChromeDriver(service, options);
    }
    
    private static IWebDriver CreateFirefoxDriver(bool headless)
    {
        new DriverManager().SetUpDriver(new FirefoxConfig());
        
        var options = new FirefoxOptions();
        
        // Common options
        options.AddArgument("--width=1920");
        options.AddArgument("--height=1080");
        
        // Headless mode
        if (headless)
        {
            options.AddArgument("--headless");
        }
        
        // Preferences
        options.SetPreference("browser.download.folderList", 2);
        options.SetPreference("browser.helperApps.neverAsk.saveToDisk", 
            "application/pdf,application/octet-stream,text/csv");
        options.SetPreference("pdfjs.disabled", true);
        
        var service = FirefoxDriverService.CreateDefaultService();
        service.SuppressInitialDiagnosticInformation = true;
        
        return new FirefoxDriver(service, options);
    }
    
    private static IWebDriver CreateEdgeDriver(bool headless)
    {
        new DriverManager().SetUpDriver(new EdgeConfig());
        
        var options = new EdgeOptions();
        
        options.AddArgument("--start-maximized");
        options.AddArgument("--disable-notifications");
        options.AddArgument("--inprivate");
        
        if (headless)
        {
            options.AddArgument("--headless=new");
            options.AddArgument("--window-size=1920,1080");
        }
        
        var service = EdgeDriverService.CreateDefaultService();
        service.SuppressInitialDiagnosticInformation = true;
        
        return new EdgeDriver(service, options);
    }
    
    public static void QuitDriver()
    {
        if (_driver.Value != null)
        {
            _driver.Value.Quit();
            _driver.Value.Dispose();
            _driver.Value = null!;
        }
    }
}
```

### 3.2 Basic WebDriver Operations

```csharp
// Examples/BasicOperations.cs
using OpenQA.Selenium;

namespace SeleniumAutomation.Examples;

public class BasicWebDriverOperations
{
    private readonly IWebDriver _driver;
    
    public BasicWebDriverOperations(IWebDriver driver)
    {
        _driver = driver;
    }
    
    // ==================== NAVIGATION ====================
    
    public void NavigationExamples()
    {
        // Navigate to URL
        _driver.Navigate().GoToUrl("https://example.com");
        
        // Alternative navigation
        _driver.Url = "https://example.com";
        
        // Browser navigation
        _driver.Navigate().Back();
        _driver.Navigate().Forward();
        _driver.Navigate().Refresh();
    }
    
    // ==================== WINDOW MANAGEMENT ====================
    
    public void WindowManagementExamples()
    {
        // Maximize window
        _driver.Manage().Window.Maximize();
        
        // Minimize window
        _driver.Manage().Window.Minimize();
        
        // Full screen
        _driver.Manage().Window.FullScreen();
        
        // Set specific size
        _driver.Manage().Window.Size = new System.Drawing.Size(1920, 1080);
        
        // Set position
        _driver.Manage().Window.Position = new System.Drawing.Point(0, 0);
        
        // Get current window handle
        string currentHandle = _driver.CurrentWindowHandle;
        
        // Get all window handles
        ReadOnlyCollection<string> allHandles = _driver.WindowHandles;
        
        // Switch to new window/tab
        foreach (string handle in allHandles)
        {
            if (handle != currentHandle)
            {
                _driver.SwitchTo().Window(handle);
                break;
            }
        }
        
        // Open new tab (Selenium 4+)
        _driver.SwitchTo().NewWindow(WindowType.Tab);
        
        // Open new window (Selenium 4+)
        _driver.SwitchTo().NewWindow(WindowType.Window);
        
        // Close current window
        _driver.Close();
        
        // Quit all windows
        _driver.Quit();
    }
    
    // ==================== PAGE INFORMATION ====================
    
    public void PageInformationExamples()
    {
        // Get page title
        string title = _driver.Title;
        
        // Get current URL
        string url = _driver.Url;
        
        // Get page source
        string source = _driver.PageSource;
    }
    
    // ==================== TIMEOUTS ====================
    
    public void TimeoutExamples()
    {
        // Implicit wait (applies to all FindElement calls)
        _driver.Manage().Timeouts().ImplicitWait = TimeSpan.FromSeconds(10);
        
        // Page load timeout
        _driver.Manage().Timeouts().PageLoad = TimeSpan.FromSeconds(60);
        
        // Script timeout (for async JavaScript)
        _driver.Manage().Timeouts().AsynchronousJavaScript = TimeSpan.FromSeconds(30);
    }
    
    // ==================== COOKIES ====================
    
    public void CookieExamples()
    {
        // Add cookie
        var cookie = new Cookie("session_id", "abc123", ".example.com", "/", DateTime.Now.AddDays(1));
        _driver.Manage().Cookies.AddCookie(cookie);
        
        // Simple cookie
        _driver.Manage().Cookies.AddCookie(new Cookie("name", "value"));
        
        // Get cookie by name
        Cookie? myCookie = _driver.Manage().Cookies.GetCookieNamed("session_id");
        
        // Get all cookies
        ReadOnlyCollection<Cookie> allCookies = _driver.Manage().Cookies.AllCookies;
        
        // Delete specific cookie
        _driver.Manage().Cookies.DeleteCookieNamed("session_id");
        
        // Delete all cookies
        _driver.Manage().Cookies.DeleteAllCookies();
    }
    
    // ==================== FRAMES & IFRAMES ====================
    
    public void FrameExamples()
    {
        // Switch to frame by index
        _driver.SwitchTo().Frame(0);
        
        // Switch to frame by name or ID
        _driver.SwitchTo().Frame("frameName");
        
        // Switch to frame by element
        IWebElement frameElement = _driver.FindElement(By.CssSelector("iframe.main-frame"));
        _driver.SwitchTo().Frame(frameElement);
        
        // Switch back to main content
        _driver.SwitchTo().DefaultContent();
        
        // Switch to parent frame
        _driver.SwitchTo().ParentFrame();
    }
    
    // ==================== ALERTS ====================
    
    public void AlertExamples()
    {
        // Switch to alert
        IAlert alert = _driver.SwitchTo().Alert();
        
        // Get alert text
        string alertText = alert.Text;
        
        // Accept alert (OK)
        alert.Accept();
        
        // Dismiss alert (Cancel)
        alert.Dismiss();
        
        // Send text to prompt
        alert.SendKeys("Some text");
        
        // Safe alert handling
        try
        {
            var alertToHandle = _driver.SwitchTo().Alert();
            alertToHandle.Accept();
        }
        catch (NoAlertPresentException)
        {
            // No alert present, continue
        }
    }
}
```

---

## 4. Locator Strategies

### 4.1 All Locator Types

```csharp
// Locators/LocatorExamples.cs
using OpenQA.Selenium;

namespace SeleniumAutomation.Examples;

public class LocatorStrategies
{
    private readonly IWebDriver _driver;
    
    public LocatorStrategies(IWebDriver driver)
    {
        _driver = driver;
    }
    
    // ==================== BY ID ====================
    // Most reliable and fastest locator
    // HTML: <input id="username" />
    
    public IWebElement ById()
    {
        return _driver.FindElement(By.Id("username"));
    }
    
    // ==================== BY NAME ====================
    // Good for form elements
    // HTML: <input name="email" />
    
    public IWebElement ByName()
    {
        return _driver.FindElement(By.Name("email"));
    }
    
    // ==================== BY CLASS NAME ====================
    // Use for elements with unique class
    // HTML: <div class="login-form" />
    
    public IWebElement ByClassName()
    {
        return _driver.FindElement(By.ClassName("login-form"));
    }
    
    // ==================== BY TAG NAME ====================
    // Use when tag is unique or to find multiple elements
    // HTML: <button>Submit</button>
    
    public ReadOnlyCollection<IWebElement> ByTagName()
    {
        return _driver.FindElements(By.TagName("button"));
    }
    
    // ==================== BY LINK TEXT ====================
    // For anchor tags with exact text
    // HTML: <a href="/login">Sign In</a>
    
    public IWebElement ByLinkText()
    {
        return _driver.FindElement(By.LinkText("Sign In"));
    }
    
    // ==================== BY PARTIAL LINK TEXT ====================
    // For anchor tags with partial text match
    // HTML: <a href="/login">Click here to Sign In</a>
    
    public IWebElement ByPartialLinkText()
    {
        return _driver.FindElement(By.PartialLinkText("Sign In"));
    }
    
    // ==================== BY CSS SELECTOR ====================
    // Powerful and versatile - RECOMMENDED
    
    public void CssSelectorExamples()
    {
        // By ID
        _driver.FindElement(By.CssSelector("#username"));
        
        // By class
        _driver.FindElement(By.CssSelector(".login-form"));
        
        // By tag
        _driver.FindElement(By.CssSelector("button"));
        
        // By attribute
        _driver.FindElement(By.CssSelector("[name='email']"));
        _driver.FindElement(By.CssSelector("[type='submit']"));
        _driver.FindElement(By.CssSelector("[data-testid='login-button']"));
        
        // Attribute contains
        _driver.FindElement(By.CssSelector("[class*='btn-primary']"));
        
        // Attribute starts with
        _driver.FindElement(By.CssSelector("[id^='user']"));
        
        // Attribute ends with
        _driver.FindElement(By.CssSelector("[id$='name']"));
        
        // Multiple classes
        _driver.FindElement(By.CssSelector(".btn.btn-primary.large"));
        
        // Descendant (any level)
        _driver.FindElement(By.CssSelector("div.container input"));
        
        // Direct child
        _driver.FindElement(By.CssSelector("form > input"));
        
        // Adjacent sibling
        _driver.FindElement(By.CssSelector("label + input"));
        
        // General sibling
        _driver.FindElement(By.CssSelector("h1 ~ p"));
        
        // Nth child
        _driver.FindElement(By.CssSelector("ul li:nth-child(2)"));
        _driver.FindElement(By.CssSelector("tr:nth-child(odd)"));
        _driver.FindElement(By.CssSelector("tr:nth-child(even)"));
        
        // First/Last child
        _driver.FindElement(By.CssSelector("ul li:first-child"));
        _driver.FindElement(By.CssSelector("ul li:last-child"));
        
        // Not selector
        _driver.FindElement(By.CssSelector("input:not([type='hidden'])"));
        
        // Multiple selectors (OR)
        _driver.FindElements(By.CssSelector("button, input[type='submit']"));
        
        // Combining selectors
        _driver.FindElement(By.CssSelector("div#main > form.login input[type='email']"));
    }
    
    // ==================== BY XPATH ====================
    // Most flexible but can be slower
    
    public void XPathExamples()
    {
        // Absolute path (not recommended)
        _driver.FindElement(By.XPath("/html/body/div/form/input"));
        
        // Relative path (recommended)
        _driver.FindElement(By.XPath("//input[@id='username']"));
        
        // By attribute
        _driver.FindElement(By.XPath("//input[@name='email']"));
        _driver.FindElement(By.XPath("//input[@type='submit']"));
        _driver.FindElement(By.XPath("//*[@data-testid='login-btn']"));
        
        // By text content
        _driver.FindElement(By.XPath("//button[text()='Submit']"));
        _driver.FindElement(By.XPath("//a[text()='Click here']"));
        
        // Contains text
        _driver.FindElement(By.XPath("//button[contains(text(),'Submit')]"));
        _driver.FindElement(By.XPath("//*[contains(text(),'Welcome')]"));
        
        // Contains attribute
        _driver.FindElement(By.XPath("//input[contains(@class,'form-control')]"));
        _driver.FindElement(By.XPath("//div[contains(@id,'user')]"));
        
        // Starts-with
        _driver.FindElement(By.XPath("//input[starts-with(@id,'user')]"));
        
        // Multiple conditions (AND)
        _driver.FindElement(By.XPath("//input[@type='text' and @name='username']"));
        
        // Multiple conditions (OR)
        _driver.FindElement(By.XPath("//input[@type='submit' or @type='button']"));
        
        // Parent
        _driver.FindElement(By.XPath("//input[@id='email']/parent::div"));
        _driver.FindElement(By.XPath("//input[@id='email']/.."));
        
        // Ancestor
        _driver.FindElement(By.XPath("//input[@id='email']/ancestor::form"));
        
        // Following sibling
        _driver.FindElement(By.XPath("//label[@for='email']/following-sibling::input"));
        
        // Preceding sibling
        _driver.FindElement(By.XPath("//input[@id='email']/preceding-sibling::label"));
        
        // Descendant
        _driver.FindElement(By.XPath("//form[@id='login']//input"));
        
        // Child
        _driver.FindElement(By.XPath("//form[@id='login']/input"));
        
        // Index (1-based)
        _driver.FindElement(By.XPath("(//input[@type='text'])[1]"));
        _driver.FindElement(By.XPath("(//input[@type='text'])[last()]"));
        _driver.FindElement(By.XPath("(//tr)[position()>1]")); // Skip header
        
        // Normalize space (trim whitespace)
        _driver.FindElement(By.XPath("//button[normalize-space(text())='Submit']"));
        
        // Case-insensitive (using translate)
        _driver.FindElement(By.XPath(
            "//button[translate(text(),'ABCDEFGHIJKLMNOPQRSTUVWXYZ','abcdefghijklmnopqrstuvwxyz')='submit']"
        ));
        
        // Not condition
        _driver.FindElement(By.XPath("//input[not(@type='hidden')]"));
    }
    
    // ==================== RELATIVE LOCATORS (Selenium 4+) ====================
    
    public void RelativeLocatorExamples()
    {
        using OpenQA.Selenium.Support.RelativeBy;
        
        IWebElement emailLabel = _driver.FindElement(By.CssSelector("label[for='email']"));
        IWebElement passwordField = _driver.FindElement(By.Id("password"));
        IWebElement submitButton = _driver.FindElement(By.CssSelector("button[type='submit']"));
        
        // Above
        IWebElement elementAbove = _driver.FindElement(
            RelativeBy.WithLocator(By.TagName("input")).Above(passwordField)
        );
        
        // Below
        IWebElement elementBelow = _driver.FindElement(
            RelativeBy.WithLocator(By.TagName("input")).Below(emailLabel)
        );
        
        // Left of
        IWebElement elementLeft = _driver.FindElement(
            RelativeBy.WithLocator(By.TagName("input")).LeftOf(submitButton)
        );
        
        // Right of
        IWebElement elementRight = _driver.FindElement(
            RelativeBy.WithLocator(By.TagName("button")).RightOf(passwordField)
        );
        
        // Near (within 50 pixels by default)
        IWebElement elementNear = _driver.FindElement(
            RelativeBy.WithLocator(By.TagName("span")).Near(emailLabel)
        );
        
        // Chained relative locators
        IWebElement chainedElement = _driver.FindElement(
            RelativeBy.WithLocator(By.TagName("input"))
                .Below(emailLabel)
                .Above(submitButton)
        );
    }
}
```

### 4.2 Locator Best Practices

```csharp
// Locators/LocatorHelper.cs
using OpenQA.Selenium;

namespace SeleniumAutomation.Core.Locators;

/// <summary>
/// Helper class for creating robust locators
/// </summary>
public static class LocatorHelper
{
    /// <summary>
    /// Locator priority (from most to least preferred):
    /// 1. data-testid / data-test / data-qa (custom test attributes)
    /// 2. ID (if unique and stable)
    /// 3. Name (for form elements)
    /// 4. CSS Selector (versatile and fast)
    /// 5. XPath (when CSS can't handle it)
    /// 6. Link Text (for links only)
    /// 7. Class Name (if unique)
    /// </summary>
    
    // ==================== RECOMMENDED PATTERNS ====================
    
    // Use data-testid (add to HTML: <button data-testid="submit-btn">)
    public static By ByTestId(string testId) => 
        By.CssSelector($"[data-testid='{testId}']");
    
    // Use data-test
    public static By ByDataTest(string value) => 
        By.CssSelector($"[data-test='{value}']");
    
    // Use data-qa
    public static By ByDataQa(string value) => 
        By.CssSelector($"[data-qa='{value}']");
    
    // Combine ID with tag for specificity
    public static By ByIdWithTag(string tag, string id) => 
        By.CssSelector($"{tag}#{id}");
    
    // ==================== ANTI-PATTERNS TO AVOID ====================
    
    /*
    ❌ AVOID THESE:
    
    1. Absolute XPath
       By.XPath("/html/body/div[1]/div[2]/form/input[3]")
       - Breaks with any DOM change
    
    2. Index-based locators without context
       By.XPath("//input[3]")
       - Position can change
    
    3. Generated/dynamic IDs
       By.Id("ember1234")
       By.Id("react-select-123-input")
       - Changes on every page load
    
    4. Styling classes only
       By.ClassName("btn-primary")
       - Can change with redesign
    
    5. Long XPath chains
       By.XPath("//div[@class='container']//div[@class='row']//div[@class='col']//button")
       - Fragile and hard to maintain
    */
    
    // ==================== ROBUST ALTERNATIVES ====================
    
    // For dynamic IDs, use partial match
    public static By ByIdContains(string partialId) => 
        By.CssSelector($"[id*='{partialId}']");
    
    public static By ByIdStartsWith(string prefix) => 
        By.CssSelector($"[id^='{prefix}']");
    
    public static By ByIdEndsWith(string suffix) => 
        By.CssSelector($"[id$='{suffix}']");
    
    // For elements without good attributes, use text
    public static By ByText(string text) => 
        By.XPath($"//*[text()='{text}']");
    
    public static By ByContainsText(string text) => 
        By.XPath($"//*[contains(text(),'{text}')]");
    
    // For buttons/links, combine type and text
    public static By ByButtonText(string text) => 
        By.XPath($"//button[normalize-space()='{text}']");
    
    public static By ByLinkContaining(string text) => 
        By.XPath($"//a[contains(.,'{text}')]");
    
    // For form fields, use label relationship
    public static By ByLabel(string labelText) => 
        By.XPath($"//label[contains(text(),'{labelText}')]/following-sibling::input");
    
    public static By ByLabelFor(string labelText) => 
        By.XPath($"//input[@id=//label[contains(text(),'{labelText}')]/@for]");
    
    // For tables
    public static By ByTableCellText(string text) => 
        By.XPath($"//td[contains(text(),'{text}')]");
    
    public static By ByTableRowContaining(string text) => 
        By.XPath($"//tr[contains(.,'{text}')]");
}
```

---

## 5. Page Object Model (POM)

### 5.1 Base Page

```csharp
// Pages/BasePage.cs
using OpenQA.Selenium;
using OpenQA.Selenium.Support.UI;
using SeleniumExtras.WaitHelpers;

namespace SeleniumAutomation.Tests.Pages;

public abstract class BasePage
{
    protected readonly IWebDriver Driver;
    protected readonly WebDriverWait Wait;
    protected readonly int DefaultTimeoutSeconds;
    
    protected BasePage(IWebDriver driver, int timeoutSeconds = 10)
    {
        Driver = driver;
        DefaultTimeoutSeconds = timeoutSeconds;
        Wait = new WebDriverWait(driver, TimeSpan.FromSeconds(timeoutSeconds));
    }
    
    // ==================== ABSTRACT PROPERTIES ====================
    
    /// <summary>
    /// Page URL path (e.g., "/login", "/dashboard")
    /// </summary>
    protected abstract string PagePath { get; }
    
    /// <summary>
    /// Element that confirms page is loaded
    /// </summary>
    protected abstract By PageLoadedIndicator { get; }
    
    // ==================== NAVIGATION ====================
    
    public virtual void NavigateTo(string baseUrl)
    {
        string fullUrl = baseUrl.TrimEnd('/') + PagePath;
        Driver.Navigate().GoToUrl(fullUrl);
        WaitForPageLoad();
    }
    
    public virtual bool IsLoaded()
    {
        try
        {
            return Wait.Until(d => d.FindElement(PageLoadedIndicator).Displayed);
        }
        catch
        {
            return false;
        }
    }
    
    public virtual void WaitForPageLoad()
    {
        Wait.Until(ExpectedConditions.ElementIsVisible(PageLoadedIndicator));
        WaitForDocumentReady();
    }
    
    // ==================== WAIT HELPERS ====================
    
    protected void WaitForDocumentReady()
    {
        Wait.Until(d => 
            ((IJavaScriptExecutor)d).ExecuteScript("return document.readyState").Equals("complete")
        );
    }
    
    protected IWebElement WaitAndFindElement(By locator)
    {
        return Wait.Until(ExpectedConditions.ElementIsVisible(locator));
    }
    
    protected IWebElement WaitForClickable(By locator)
    {
        return Wait.Until(ExpectedConditions.ElementToBeClickable(locator));
    }
    
    protected bool WaitForInvisibility(By locator)
    {
        return Wait.Until(ExpectedConditions.InvisibilityOfElementLocated(locator));
    }
    
    protected void WaitForTextInElement(By locator, string text)
    {
        Wait.Until(ExpectedConditions.TextToBePresentInElementLocated(locator, text));
    }
    
    protected ReadOnlyCollection<IWebElement> WaitForElements(By locator, int minCount = 1)
    {
        return Wait.Until(d =>
        {
            var elements = d.FindElements(locator);
            return elements.Count >= minCount ? elements : null;
        })!;
    }
    
    // ==================== ELEMENT INTERACTIONS ====================
    
    protected void Click(By locator)
    {
        WaitForClickable(locator).Click();
    }
    
    protected void SendKeys(By locator, string text)
    {
        var element = WaitAndFindElement(locator);
        element.Clear();
        element.SendKeys(text);
    }
    
    protected void ClearAndType(By locator, string text)
    {
        var element = WaitAndFindElement(locator);
        element.Clear();
        element.SendKeys(text);
    }
    
    protected string GetText(By locator)
    {
        return WaitAndFindElement(locator).Text;
    }
    
    protected string GetValue(By locator)
    {
        return WaitAndFindElement(locator).GetAttribute("value") ?? string.Empty;
    }
    
    protected bool IsDisplayed(By locator)
    {
        try
        {
            return Driver.FindElement(locator).Displayed;
        }
        catch (NoSuchElementException)
        {
            return false;
        }
    }
    
    protected bool IsEnabled(By locator)
    {
        try
        {
            return Driver.FindElement(locator).Enabled;
        }
        catch (NoSuchElementException)
        {
            return false;
        }
    }
    
    // ==================== SELECT DROPDOWN ====================
    
    protected void SelectByText(By locator, string text)
    {
        var select = new SelectElement(WaitAndFindElement(locator));
        select.SelectByText(text);
    }
    
    protected void SelectByValue(By locator, string value)
    {
        var select = new SelectElement(WaitAndFindElement(locator));
        select.SelectByValue(value);
    }
    
    protected void SelectByIndex(By locator, int index)
    {
        var select = new SelectElement(WaitAndFindElement(locator));
        select.SelectByIndex(index);
    }
    
    protected string GetSelectedText(By locator)
    {
        var select = new SelectElement(WaitAndFindElement(locator));
        return select.SelectedOption.Text;
    }
    
    // ==================== JAVASCRIPT HELPERS ====================
    
    protected void ScrollToElement(By locator)
    {
        var element = WaitAndFindElement(locator);
        ((IJavaScriptExecutor)Driver).ExecuteScript(
            "arguments[0].scrollIntoView({behavior: 'smooth', block: 'center'});", 
            element
        );
    }
    
    protected void ClickWithJavaScript(By locator)
    {
        var element = WaitAndFindElement(locator);
        ((IJavaScriptExecutor)Driver).ExecuteScript("arguments[0].click();", element);
    }
    
    protected void SetValueWithJavaScript(By locator, string value)
    {
        var element = WaitAndFindElement(locator);
        ((IJavaScriptExecutor)Driver).ExecuteScript(
            $"arguments[0].value = '{value}';", 
            element
        );
    }
    
    protected void HighlightElement(By locator)
    {
        var element = WaitAndFindElement(locator);
        ((IJavaScriptExecutor)Driver).ExecuteScript(
            "arguments[0].style.border='3px solid red'", 
            element
        );
    }
    
    protected T ExecuteScript<T>(string script, params object[] args)
    {
        return (T)((IJavaScriptExecutor)Driver).ExecuteScript(script, args);
    }
    
    // ==================== PAGE INFO ====================
    
    public string GetPageTitle() => Driver.Title;
    
    public string GetCurrentUrl() => Driver.Url;
    
    public string GetPageSource() => Driver.PageSource;
}
```

### 5.2 Login Page Example

```csharp
// Pages/LoginPage.cs
using OpenQA.Selenium;

namespace SeleniumAutomation.Tests.Pages;

public class LoginPage : BasePage
{
    // ==================== LOCATORS ====================
    
    private static class Locators
    {
        // Using data-testid (recommended)
        public static By UsernameField => By.CssSelector("[data-testid='username']");
        public static By PasswordField => By.CssSelector("[data-testid='password']");
        public static By LoginButton => By.CssSelector("[data-testid='login-button']");
        public static By RememberMeCheckbox => By.CssSelector("[data-testid='remember-me']");
        public static By ForgotPasswordLink => By.LinkText("Forgot Password?");
        
        // Error messages
        public static By ErrorMessage => By.CssSelector(".error-message, .alert-danger");
        public static By UsernameError => By.CssSelector("[data-testid='username-error']");
        public static By PasswordError => By.CssSelector("[data-testid='password-error']");
        
        // Page elements
        public static By LoginForm => By.CssSelector("form.login-form, #login-form");
        public static By PageHeader => By.CssSelector("h1, .login-header");
        
        // Loading indicator
        public static By LoadingSpinner => By.CssSelector(".spinner, .loading");
    }
    
    // ==================== CONSTRUCTOR ====================
    
    public LoginPage(IWebDriver driver) : base(driver)
    {
    }
    
    // ==================== PAGE PROPERTIES ====================
    
    protected override string PagePath => "/login";
    
    protected override By PageLoadedIndicator => Locators.LoginForm;
    
    // ==================== PAGE ACTIONS ====================
    
    /// <summary>
    /// Enter username in the username field
    /// </summary>
    public LoginPage EnterUsername(string username)
    {
        ClearAndType(Locators.UsernameField, username);
        return this;
    }
    
    /// <summary>
    /// Enter password in the password field
    /// </summary>
    public LoginPage EnterPassword(string password)
    {
        ClearAndType(Locators.PasswordField, password);
        return this;
    }
    
    /// <summary>
    /// Click the login button
    /// </summary>
    public void ClickLoginButton()
    {
        Click(Locators.LoginButton);
    }
    
    /// <summary>
    /// Check the remember me checkbox
    /// </summary>
    public LoginPage CheckRememberMe()
    {
        var checkbox = WaitAndFindElement(Locators.RememberMeCheckbox);
        if (!checkbox.Selected)
        {
            checkbox.Click();
        }
        return this;
    }
    
    /// <summary>
    /// Uncheck the remember me checkbox
    /// </summary>
    public LoginPage UncheckRememberMe()
    {
        var checkbox = WaitAndFindElement(Locators.RememberMeCheckbox);
        if (checkbox.Selected)
        {
            checkbox.Click();
        }
        return this;
    }
    
    /// <summary>
    /// Click forgot password link
    /// </summary>
    public ForgotPasswordPage ClickForgotPassword()
    {
        Click(Locators.ForgotPasswordLink);
        return new ForgotPasswordPage(Driver);
    }
    
    // ==================== COMPOSITE ACTIONS ====================
    
    /// <summary>
    /// Perform complete login action
    /// </summary>
    public HomePage LoginAs(string username, string password)
    {
        EnterUsername(username);
        EnterPassword(password);
        ClickLoginButton();
        
        // Wait for login to complete
        WaitForInvisibility(Locators.LoadingSpinner);
        
        return new HomePage(Driver);
    }
    
    /// <summary>
    /// Login with credentials and remember me
    /// </summary>
    public HomePage LoginWithRememberMe(string username, string password)
    {
        EnterUsername(username)
            .EnterPassword(password)
            .CheckRememberMe()
            .ClickLoginButton();
        
        return new HomePage(Driver);
    }
    
    /// <summary>
    /// Attempt login expecting failure
    /// </summary>
    public LoginPage LoginExpectingError(string username, string password)
    {
        EnterUsername(username);
        EnterPassword(password);
        ClickLoginButton();
        return this;
    }
    
    // ==================== VALIDATION METHODS ====================
    
    /// <summary>
    /// Check if error message is displayed
    /// </summary>
    public bool IsErrorMessageDisplayed()
    {
        try
        {
            return Wait.Until(d => d.FindElement(Locators.ErrorMessage).Displayed);
        }
        catch
        {
            return false;
        }
    }
    
    /// <summary>
    /// Get the error message text
    /// </summary>
    public string GetErrorMessage()
    {
        return GetText(Locators.ErrorMessage);
    }
    
    /// <summary>
    /// Get username field validation error
    /// </summary>
    public string GetUsernameError()
    {
        return IsDisplayed(Locators.UsernameError) 
            ? GetText(Locators.UsernameError) 
            : string.Empty;
    }
    
    /// <summary>
    /// Get password field validation error
    /// </summary>
    public string GetPasswordError()
    {
        return IsDisplayed(Locators.PasswordError) 
            ? GetText(Locators.PasswordError) 
            : string.Empty;
    }
    
    /// <summary>
    /// Check if login button is enabled
    /// </summary>
    public bool IsLoginButtonEnabled()
    {
        return IsEnabled(Locators.LoginButton);
    }
    
    /// <summary>
    /// Get page header text
    /// </summary>
    public string GetPageHeaderText()
    {
        return GetText(Locators.PageHeader);
    }
}
```

### 5.3 Home Page Example

```csharp
// Pages/HomePage.cs
using OpenQA.Selenium;

namespace SeleniumAutomation.Tests.Pages;

public class HomePage : BasePage
{
    // ==================== LOCATORS ====================
    
    private static class Locators
    {
        public static By WelcomeMessage => By.CssSelector("[data-testid='welcome-message']");
        public static By UserMenu => By.CssSelector("[data-testid='user-menu']");
        public static By LogoutButton => By.CssSelector("[data-testid='logout-button']");
        public static By SearchBox => By.CssSelector("[data-testid='search-box']");
        public static By NotificationBell => By.CssSelector("[data-testid='notifications']");
        public static By NotificationCount => By.CssSelector("[data-testid='notification-count']");
        public static By DashboardCard => By.CssSelector(".dashboard-card");
        public static By SidebarMenu => By.CssSelector(".sidebar-menu");
        public static By MainContent => By.CssSelector("main, .main-content");
    }
    
    // ==================== CONSTRUCTOR ====================
    
    public HomePage(IWebDriver driver) : base(driver)
    {
    }
    
    // ==================== PAGE PROPERTIES ====================
    
    protected override string PagePath => "/home";
    
    protected override By PageLoadedIndicator => Locators.MainContent;
    
    // ==================== PAGE ACTIONS ====================
    
    public string GetWelcomeMessage()
    {
        return GetText(Locators.WelcomeMessage);
    }
    
    public HomePage OpenUserMenu()
    {
        Click(Locators.UserMenu);
        return this;
    }
    
    public LoginPage Logout()
    {
        OpenUserMenu();
        Click(Locators.LogoutButton);
        return new LoginPage(Driver);
    }
    
    public HomePage Search(string query)
    {
        ClearAndType(Locators.SearchBox, query);
        WaitAndFindElement(Locators.SearchBox).SendKeys(Keys.Enter);
        return this;
    }
    
    public int GetNotificationCount()
    {
        var countText = GetText(Locators.NotificationCount);
        return int.TryParse(countText, out int count) ? count : 0;
    }
    
    public HomePage ClickNotifications()
    {
        Click(Locators.NotificationBell);
        return this;
    }
    
    public int GetDashboardCardsCount()
    {
        return Driver.FindElements(Locators.DashboardCard).Count;
    }
    
    public bool IsSidebarVisible()
    {
        return IsDisplayed(Locators.SidebarMenu);
    }
}
```

### 5.4 Page Components

```csharp
// Pages/Components/HeaderComponent.cs
using OpenQA.Selenium;

namespace SeleniumAutomation.Tests.Pages.Components;

public class HeaderComponent
{
    private readonly IWebDriver _driver;
    private readonly WebDriverWait _wait;
    
    private static class Locators
    {
        public static By Header => By.CssSelector("header, .header");
        public static By Logo => By.CssSelector("[data-testid='logo']");
        public static By NavigationMenu => By.CssSelector("nav, .navigation");
        public static By NavLinks => By.CssSelector("nav a, .nav-link");
        public static By UserAvatar => By.CssSelector("[data-testid='user-avatar']");
        public static By SearchIcon => By.CssSelector("[data-testid='search-icon']");
    }
    
    public HeaderComponent(IWebDriver driver)
    {
        _driver = driver;
        _wait = new WebDriverWait(driver, TimeSpan.FromSeconds(10));
    }
    
    public bool IsDisplayed()
    {
        try
        {
            return _driver.FindElement(Locators.Header).Displayed;
        }
        catch
        {
            return false;
        }
    }
    
    public void ClickLogo()
    {
        _wait.Until(ExpectedConditions.ElementToBeClickable(Locators.Logo)).Click();
    }
    
    public void NavigateTo(string linkText)
    {
        var links = _driver.FindElements(Locators.NavLinks);
        var targetLink = links.FirstOrDefault(l => l.Text.Contains(linkText, StringComparison.OrdinalIgnoreCase));
        targetLink?.Click();
    }
    
    public IEnumerable<string> GetNavigationLinks()
    {
        return _driver.FindElements(Locators.NavLinks).Select(l => l.Text);
    }
    
    public void ClickUserAvatar()
    {
        _wait.Until(ExpectedConditions.ElementToBeClickable(Locators.UserAvatar)).Click();
    }
    
    public void OpenSearch()
    {
        _wait.Until(ExpectedConditions.ElementToBeClickable(Locators.SearchIcon)).Click();
    }
}
```

```csharp
// Pages/Components/ModalComponent.cs
using OpenQA.Selenium;

namespace SeleniumAutomation.Tests.Pages.Components;

public class ModalComponent
{
    private readonly IWebDriver _driver;
    private readonly WebDriverWait _wait;
    
    private static class Locators
    {
        public static By ModalContainer => By.CssSelector(".modal, [role='dialog']");
        public static By ModalTitle => By.CssSelector(".modal-title, [data-testid='modal-title']");
        public static By ModalBody => By.CssSelector(".modal-body, [data-testid='modal-body']");
        public static By CloseButton => By.CssSelector(".modal .close, [data-testid='modal-close']");
        public static By ConfirmButton => By.CssSelector("[data-testid='modal-confirm'], .btn-primary");
        public static By CancelButton => By.CssSelector("[data-testid='modal-cancel'], .btn-secondary");
        public static By Overlay => By.CssSelector(".modal-backdrop, .overlay");
    }
    
    public ModalComponent(IWebDriver driver)
    {
        _driver = driver;
        _wait = new WebDriverWait(driver, TimeSpan.FromSeconds(10));
    }
    
    public bool IsOpen()
    {
        try
        {
            return _wait.Until(d => d.FindElement(Locators.ModalContainer).Displayed);
        }
        catch
        {
            return false;
        }
    }
    
    public void WaitForModal()
    {
        _wait.Until(ExpectedConditions.ElementIsVisible(Locators.ModalContainer));
    }
    
    public string GetTitle()
    {
        return _driver.FindElement(Locators.ModalTitle).Text;
    }
    
    public string GetBodyText()
    {
        return _driver.FindElement(Locators.ModalBody).Text;
    }
    
    public void Close()
    {
        _wait.Until(ExpectedConditions.ElementToBeClickable(Locators.CloseButton)).Click();
        WaitForModalToClose();
    }
    
    public void Confirm()
    {
        _wait.Until(ExpectedConditions.ElementToBeClickable(Locators.ConfirmButton)).Click();
        WaitForModalToClose();
    }
    
    public void Cancel()
    {
        _wait.Until(ExpectedConditions.ElementToBeClickable(Locators.CancelButton)).Click();
        WaitForModalToClose();
    }
    
    public void ClickOutside()
    {
        _driver.FindElement(Locators.Overlay).Click();
        WaitForModalToClose();
    }
    
    private void WaitForModalToClose()
    {
        _wait.Until(ExpectedConditions.InvisibilityOfElementLocated(Locators.ModalContainer));
    }
}
```

### 5.5 Page with Components

```csharp
// Pages/DashboardPage.cs
using OpenQA.Selenium;
using SeleniumAutomation.Tests.Pages.Components;

namespace SeleniumAutomation.Tests.Pages;

public class DashboardPage : BasePage
{
    // ==================== COMPONENTS ====================
    
    public HeaderComponent Header { get; }
    public SidebarComponent Sidebar { get; }
    public ModalComponent Modal { get; }
    
    // ==================== LOCATORS ====================
    
    private static class Locators
    {
        public static By DashboardContainer => By.CssSelector("[data-testid='dashboard']");
        public static By StatsCards => By.CssSelector("[data-testid='stat-card']");
        public static By ChartContainer => By.CssSelector("[data-testid='chart']");
        public static By RecentActivityList => By.CssSelector("[data-testid='recent-activity'] li");
        public static By RefreshButton => By.CssSelector("[data-testid='refresh-btn']");
        public static By DateRangePicker => By.CssSelector("[data-testid='date-range']");
        public static By ExportButton => By.CssSelector("[data-testid='export-btn']");
    }
    
    // ==================== CONSTRUCTOR ====================
    
    public DashboardPage(IWebDriver driver) : base(driver)
    {
        Header = new HeaderComponent(driver);
        Sidebar = new SidebarComponent(driver);
        Modal = new ModalComponent(driver);
    }
    
    protected override string PagePath => "/dashboard";
    
    protected override By PageLoadedIndicator => Locators.DashboardContainer;
    
    // ==================== PAGE ACTIONS ====================
    
    public List<DashboardStat> GetStats()
    {
        var cards = WaitForElements(Locators.StatsCards);
        return cards.Select(card => new DashboardStat
        {
            Title = card.FindElement(By.CssSelector(".stat-title")).Text,
            Value = card.FindElement(By.CssSelector(".stat-value")).Text,
            Change = card.FindElement(By.CssSelector(".stat-change")).Text
        }).ToList();
    }
    
    public int GetRecentActivityCount()
    {
        return Driver.FindElements(Locators.RecentActivityList).Count;
    }
    
    public DashboardPage RefreshData()
    {
        Click(Locators.RefreshButton);
        WaitForDocumentReady();
        return this;
    }
    
    public DashboardPage SelectDateRange(string range)
    {
        Click(Locators.DateRangePicker);
        Click(By.XPath($"//li[text()='{range}']"));
        return this;
    }
    
    public void ExportData()
    {
        Click(Locators.ExportButton);
        Modal.WaitForModal();
    }
}

public class DashboardStat
{
    public string Title { get; set; } = string.Empty;
    public string Value { get; set; } = string.Empty;
    public string Change { get; set; } = string.Empty;
}
```

---

## 6. Waits & Synchronization

### 6.1 Wait Helper Class

```csharp
// Helpers/WaitHelper.cs
using OpenQA.Selenium;
using OpenQA.Selenium.Support.UI;
using SeleniumExtras.WaitHelpers;

namespace SeleniumAutomation.Core.Helpers;

public class WaitHelper
{
    private readonly IWebDriver _driver;
    private readonly int _defaultTimeoutSeconds;
    
    public WaitHelper(IWebDriver driver, int defaultTimeoutSeconds = 10)
    {
        _driver = driver;
        _defaultTimeoutSeconds = defaultTimeoutSeconds;
    }
    
    private WebDriverWait CreateWait(int? timeoutSeconds = null)
    {
        return new WebDriverWait(_driver, TimeSpan.FromSeconds(timeoutSeconds ?? _defaultTimeoutSeconds));
    }
    
    // ==================== ELEMENT VISIBILITY ====================
    
    /// <summary>
    /// Wait for element to be visible
    /// </summary>
    public IWebElement WaitForVisible(By locator, int? timeoutSeconds = null)
    {
        return CreateWait(timeoutSeconds)
            .Until(ExpectedConditions.ElementIsVisible(locator));
    }
    
    /// <summary>
    /// Wait for element to be invisible/disappear
    /// </summary>
    public bool WaitForInvisible(By locator, int? timeoutSeconds = null)
    {
        return CreateWait(timeoutSeconds)
            .Until(ExpectedConditions.InvisibilityOfElementLocated(locator));
    }
    
    /// <summary>
    /// Wait for element to exist in DOM (may not be visible)
    /// </summary>
    public IWebElement WaitForExists(By locator, int? timeoutSeconds = null)
    {
        return CreateWait(timeoutSeconds)
            .Until(ExpectedConditions.ElementExists(locator));
    }
    
    // ==================== ELEMENT STATE ====================
    
    /// <summary>
    /// Wait for element to be clickable
    /// </summary>
    public IWebElement WaitForClickable(By locator, int? timeoutSeconds = null)
    {
        return CreateWait(timeoutSeconds)
            .Until(ExpectedConditions.ElementToBeClickable(locator));
    }
    
    /// <summary>
    /// Wait for element to be clickable
    /// </summary>
    public IWebElement WaitForClickable(IWebElement element, int? timeoutSeconds = null)
    {
        return CreateWait(timeoutSeconds)
            .Until(ExpectedConditions.ElementToBeClickable(element));
    }
    
    /// <summary>
    /// Wait for element to be selected (checkbox, radio)
    /// </summary>
    public bool WaitForSelected(By locator, int? timeoutSeconds = null)
    {
        return CreateWait(timeoutSeconds)
            .Until(ExpectedConditions.ElementToBeSelected(locator));
    }
    
    /// <summary>
    /// Wait for element selection state
    /// </summary>
    public bool WaitForSelectionState(By locator, bool selected, int? timeoutSeconds = null)
    {
        return CreateWait(timeoutSeconds)
            .Until(ExpectedConditions.ElementSelectionStateToBe(locator, selected));
    }
    
    // ==================== TEXT & ATTRIBUTES ====================
    
    /// <summary>
    /// Wait for text to be present in element
    /// </summary>
    public bool WaitForText(By locator, string text, int? timeoutSeconds = null)
    {
        return CreateWait(timeoutSeconds)
            .Until(ExpectedConditions.TextToBePresentInElementLocated(locator, text));
    }
    
    /// <summary>
    /// Wait for text to be present in element value
    /// </summary>
    public bool WaitForTextInValue(By locator, string text, int? timeoutSeconds = null)
    {
        return CreateWait(timeoutSeconds)
            .Until(ExpectedConditions.TextToBePresentInElementValue(locator, text));
    }
    
    /// <summary>
    /// Wait for attribute to contain value
    /// </summary>
    public bool WaitForAttributeContains(By locator, string attribute, string value, int? timeoutSeconds = null)
    {
        return CreateWait(timeoutSeconds)
            .Until(d =>
            {
                try
                {
                    var element = d.FindElement(locator);
                    var attrValue = element.GetAttribute(attribute);
                    return attrValue?.Contains(value) ?? false;
                }
                catch
                {
                    return false;
                }
            });
    }
    
    /// <summary>
    /// Wait for attribute to equal value
    /// </summary>
    public bool WaitForAttributeEquals(By locator, string attribute, string value, int? timeoutSeconds = null)
    {
        return CreateWait(timeoutSeconds)
            .Until(d =>
            {
                try
                {
                    var element = d.FindElement(locator);
                    var attrValue = element.GetAttribute(attribute);
                    return attrValue == value;
                }
                catch
                {
                    return false;
                }
            });
    }
    
    // ==================== FRAME & WINDOW ====================
    
    /// <summary>
    /// Wait for frame and switch to it
    /// </summary>
    public IWebDriver WaitForFrameAndSwitch(By locator, int? timeoutSeconds = null)
    {
        return CreateWait(timeoutSeconds)
            .Until(ExpectedConditions.FrameToBeAvailableAndSwitchToIt(locator));
    }
    
    /// <summary>
    /// Wait for frame by name/ID and switch to it
    /// </summary>
    public IWebDriver WaitForFrameAndSwitch(string frameNameOrId, int? timeoutSeconds = null)
    {
        return CreateWait(timeoutSeconds)
            .Until(ExpectedConditions.FrameToBeAvailableAndSwitchToIt(frameNameOrId));
    }
    
    /// <summary>
    /// Wait for new window/tab to open
    /// </summary>
    public bool WaitForNewWindow(int expectedCount, int? timeoutSeconds = null)
    {
        return CreateWait(timeoutSeconds)
            .Until(d => d.WindowHandles.Count >= expectedCount);
    }
    
    // ==================== PAGE STATE ====================
    
    /// <summary>
    /// Wait for URL to contain string
    /// </summary>
    public bool WaitForUrlContains(string urlPart, int? timeoutSeconds = null)
    {
        return CreateWait(timeoutSeconds)
            .Until(ExpectedConditions.UrlContains(urlPart));
    }
    
    /// <summary>
    /// Wait for URL to match exactly
    /// </summary>
    public bool WaitForUrlEquals(string url, int? timeoutSeconds = null)
    {
        return CreateWait(timeoutSeconds)
            .Until(ExpectedConditions.UrlToBe(url));
    }
    
    /// <summary>
    /// Wait for URL to match regex
    /// </summary>
    public bool WaitForUrlMatches(string regex, int? timeoutSeconds = null)
    {
        return CreateWait(timeoutSeconds)
            .Until(ExpectedConditions.UrlMatches(regex));
    }
    
    /// <summary>
    /// Wait for title to contain string
    /// </summary>
    public bool WaitForTitleContains(string title, int? timeoutSeconds = null)
    {
        return CreateWait(timeoutSeconds)
            .Until(ExpectedConditions.TitleContains(title));
    }
    
    /// <summary>
    /// Wait for document ready state
    /// </summary>
    public void WaitForDocumentReady(int? timeoutSeconds = null)
    {
        CreateWait(timeoutSeconds)
            .Until(d => ((IJavaScriptExecutor)d)
                .ExecuteScript("return document.readyState").Equals("complete"));
    }
    
    /// <summary>
    /// Wait for jQuery AJAX calls to complete
    /// </summary>
    public void WaitForAjax(int? timeoutSeconds = null)
    {
        CreateWait(timeoutSeconds)
            .Until(d =>
            {
                try
                {
                    return (bool)((IJavaScriptExecutor)d)
                        .ExecuteScript("return jQuery.active == 0");
                }
                catch
                {
                    return true; // jQuery not present
                }
            });
    }
    
    /// <summary>
    /// Wait for Angular to be ready
    /// </summary>
    public void WaitForAngular(int? timeoutSeconds = null)
    {
        CreateWait(timeoutSeconds)
            .Until(d =>
            {
                try
                {
                    var script = @"
                        if (window.angular) {
                            var injector = window.angular.element('body').injector();
                            var $http = injector.get('$http');
                            return $http.pendingRequests.length === 0;
                        }
                        if (window.getAllAngularTestabilities) {
                            return window.getAllAngularTestabilities().every(t => t.isStable());
                        }
                        return true;
                    ";
                    return (bool)((IJavaScriptExecutor)d).ExecuteScript(script);
                }
                catch
                {
                    return true;
                }
            });
    }
    
    // ==================== ALERT ====================
    
    /// <summary>
    /// Wait for alert to be present
    /// </summary>
    public IAlert WaitForAlert(int? timeoutSeconds = null)
    {
        return CreateWait(timeoutSeconds)
            .Until(ExpectedConditions.AlertIsPresent());
    }
    
    /// <summary>
    /// Wait for alert state
    /// </summary>
    public bool WaitForAlertState(bool present, int? timeoutSeconds = null)
    {
        return CreateWait(timeoutSeconds)
            .Until(ExpectedConditions.AlertState(present));
    }
    
    // ==================== MULTIPLE ELEMENTS ====================
    
    /// <summary>
    /// Wait for at least one element to be visible
    /// </summary>
    public ReadOnlyCollection<IWebElement> WaitForAnyVisible(By locator, int? timeoutSeconds = null)
    {
        return CreateWait(timeoutSeconds)
            .Until(ExpectedConditions.VisibilityOfAllElementsLocatedBy(locator));
    }
    
    /// <summary>
    /// Wait for all elements to be present
    /// </summary>
    public ReadOnlyCollection<IWebElement> WaitForAllPresent(By locator, int? timeoutSeconds = null)
    {
        return CreateWait(timeoutSeconds)
            .Until(ExpectedConditions.PresenceOfAllElementsLocatedBy(locator));
    }
    
    /// <summary>
    /// Wait for minimum number of elements
    /// </summary>
    public ReadOnlyCollection<IWebElement> WaitForMinimumElements(By locator, int count, int? timeoutSeconds = null)
    {
        return CreateWait(timeoutSeconds)
            .Until(d =>
            {
                var elements = d.FindElements(locator);
                return elements.Count >= count ? elements : null;
            })!;
    }
    
    // ==================== CUSTOM WAITS ====================
    
    /// <summary>
    /// Wait for custom condition
    /// </summary>
    public T WaitFor<T>(Func<IWebDriver, T> condition, int? timeoutSeconds = null)
    {
        return CreateWait(timeoutSeconds).Until(condition);
    }
    
    /// <summary>
    /// Wait for condition to be true
    /// </summary>
    public bool WaitUntilTrue(Func<bool> condition, int? timeoutSeconds = null)
    {
        return CreateWait(timeoutSeconds)
            .Until(_ => condition());
    }
    
    /// <summary>
    /// Retry action until success or timeout
    /// </summary>
    public T RetryUntilSuccess<T>(Func<T> action, int? timeoutSeconds = null)
    {
        return CreateWait(timeoutSeconds)
            .Until(_ =>
            {
                try
                {
                    return action();
                }
                catch
                {
                    return default!;
                }
            });
    }
    
    // ==================== STALENESS ====================
    
    /// <summary>
    /// Wait for element to become stale (removed from DOM)
    /// </summary>
    public bool WaitForStale(IWebElement element, int? timeoutSeconds = null)
    {
        return CreateWait(timeoutSeconds)
            .Until(ExpectedConditions.StalenessOf(element));
    }
    
    // ==================== FLUENT WAIT ====================
    
    /// <summary>
    /// Create a fluent wait with polling interval
    /// </summary>
    public IWebElement FluentWaitFor(
        By locator, 
        int timeoutSeconds, 
        int pollingMilliseconds = 500,
        params Type[] exceptionsToIgnore)
    {
        var wait = new DefaultWait<IWebDriver>(_driver)
        {
            Timeout = TimeSpan.FromSeconds(timeoutSeconds),
            PollingInterval = TimeSpan.FromMilliseconds(pollingMilliseconds)
        };
        
        foreach (var exception in exceptionsToIgnore)
        {
            wait.IgnoreExceptionTypes(exception);
        }
        
        return wait.Until(d => d.FindElement(locator));
    }
}
```

### 6.2 Wait Strategy Comparison

```csharp
/*
┌─────────────────────────────────────────────────────────────────────────────┐
│                         WAIT STRATEGIES COMPARISON                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│ 1. IMPLICIT WAIT                                                             │
│    - Set once, applies to ALL FindElement calls                              │
│    - NOT recommended (hides real issues, slows down tests)                   │
│                                                                              │
│    driver.Manage().Timeouts().ImplicitWait = TimeSpan.FromSeconds(10);       │
│                                                                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│ 2. EXPLICIT WAIT (RECOMMENDED)                                               │
│    - Wait for specific condition                                             │
│    - Most flexible and reliable                                              │
│                                                                              │
│    var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(10));           │
│    var element = wait.Until(ExpectedConditions.ElementIsVisible(locator));   │
│                                                                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│ 3. FLUENT WAIT                                                               │
│    - Explicit wait with configurable polling                                 │
│    - Can ignore specific exceptions                                          │
│                                                                              │
│    var wait = new DefaultWait<IWebDriver>(driver)                            │
│    {                                                                         │
│        Timeout = TimeSpan.FromSeconds(30),                                   │
│        PollingInterval = TimeSpan.FromMilliseconds(250)                      │
│    };                                                                        │
│    wait.IgnoreExceptionTypes(typeof(NoSuchElementException));                │
│                                                                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│ 4. THREAD.SLEEP (NEVER USE!)                                                 │
│    - Hard-coded delay                                                        │
│    - Slows tests, doesn't adapt to conditions                                │
│    - Only acceptable for debugging                                           │
│                                                                              │
│    Thread.Sleep(5000); // ❌ DON'T DO THIS                                   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
*/
```

---

## 7. Advanced Interactions

### 7.1 Actions Class

```csharp
// Helpers/ActionsHelper.cs
using OpenQA.Selenium;
using OpenQA.Selenium.Interactions;

namespace SeleniumAutomation.Core.Helpers;

public class ActionsHelper
{
    private readonly IWebDriver _driver;
    private Actions Actions => new Actions(_driver);
    
    public ActionsHelper(IWebDriver driver)
    {
        _driver = driver;
    }
    
    // ==================== MOUSE ACTIONS ====================
    
    /// <summary>
    /// Click on element
    /// </summary>
    public void Click(IWebElement element)
    {
        Actions.Click(element).Perform();
    }
    
    /// <summary>
    /// Double click on element
    /// </summary>
    public void DoubleClick(IWebElement element)
    {
        Actions.DoubleClick(element).Perform();
    }
    
    /// <summary>
    /// Right click (context click)
    /// </summary>
    public void RightClick(IWebElement element)
    {
        Actions.ContextClick(element).Perform();
    }
    
    /// <summary>
    /// Hover over element
    /// </summary>
    public void Hover(IWebElement element)
    {
        Actions.MoveToElement(element).Perform();
    }
    
    /// <summary>
    /// Hover with offset
    /// </summary>
    public void HoverWithOffset(IWebElement element, int offsetX, int offsetY)
    {
        Actions.MoveToElement(element, offsetX, offsetY).Perform();
    }
    
    /// <summary>
    /// Click and hold
    /// </summary>
    public void ClickAndHold(IWebElement element)
    {
        Actions.ClickAndHold(element).Perform();
    }
    
    /// <summary>
    /// Release mouse button
    /// </summary>
    public void Release()
    {
        Actions.Release().Perform();
    }
    
    // ==================== DRAG AND DROP ====================
    
    /// <summary>
    /// Drag and drop element to target
    /// </summary>
    public void DragAndDrop(IWebElement source, IWebElement target)
    {
        Actions.DragAndDrop(source, target).Perform();
    }
    
    /// <summary>
    /// Drag and drop by offset
    /// </summary>
    public void DragAndDropByOffset(IWebElement source, int offsetX, int offsetY)
    {
        Actions.DragAndDropToOffset(source, offsetX, offsetY).Perform();
    }
    
    /// <summary>
    /// Drag and drop with explicit actions (for problematic elements)
    /// </summary>
    public void DragAndDropExplicit(IWebElement source, IWebElement target)
    {
        Actions
            .ClickAndHold(source)
            .MoveToElement(target)
            .Release(target)
            .Perform();
    }
    
    // ==================== KEYBOARD ACTIONS ====================
    
    /// <summary>
    /// Send keys to active element
    /// </summary>
    public void SendKeys(string keys)
    {
        Actions.SendKeys(keys).Perform();
    }
    
    /// <summary>
    /// Send keys to specific element
    /// </summary>
    public void SendKeys(IWebElement element, string keys)
    {
        Actions.SendKeys(element, keys).Perform();
    }
    
    /// <summary>
    /// Key down (press and hold)
    /// </summary>
    public void KeyDown(string key)
    {
        Actions.KeyDown(key).Perform();
    }
    
    /// <summary>
    /// Key up (release)
    /// </summary>
    public void KeyUp(string key)
    {
        Actions.KeyUp(key).Perform();
    }
    
    /// <summary>
    /// Press key combination
    /// </summary>
    public void KeyCombination(string modifier, string key)
    {
        Actions
            .KeyDown(modifier)
            .SendKeys(key)
            .KeyUp(modifier)
            .Perform();
    }
    
    /// <summary>
    /// Select all (Ctrl+A)
    /// </summary>
    public void SelectAll()
    {
        KeyCombination(Keys.Control, "a");
    }
    
    /// <summary>
    /// Copy (Ctrl+C)
    /// </summary>
    public void Copy()
    {
        KeyCombination(Keys.Control, "c");
    }
    
    /// <summary>
    /// Paste (Ctrl+V)
    /// </summary>
    public void Paste()
    {
        KeyCombination(Keys.Control, "v");
    }
    
    /// <summary>
    /// Cut (Ctrl+X)
    /// </summary>
    public void Cut()
    {
        KeyCombination(Keys.Control, "x");
    }
    
    /// <summary>
    /// Undo (Ctrl+Z)
    /// </summary>
    public void Undo()
    {
        KeyCombination(Keys.Control, "z");
    }
    
    /// <summary>
    /// Tab key
    /// </summary>
    public void Tab()
    {
        Actions.SendKeys(Keys.Tab).Perform();
    }
    
    /// <summary>
    /// Escape key
    /// </summary>
    public void Escape()
    {
        Actions.SendKeys(Keys.Escape).Perform();
    }
    
    /// <summary>
    /// Enter key
    /// </summary>
    public void Enter()
    {
        Actions.SendKeys(Keys.Enter).Perform();
    }
    
    // ==================== SCROLL ACTIONS ====================
    
    /// <summary>
    /// Scroll to element
    /// </summary>
    public void ScrollToElement(IWebElement element)
    {
        Actions.ScrollToElement(element).Perform();
    }
    
    /// <summary>
    /// Scroll by amount
    /// </summary>
    public void ScrollByAmount(int deltaX, int deltaY)
    {
        Actions.ScrollByAmount(deltaX, deltaY).Perform();
    }
    
    /// <summary>
    /// Scroll from origin
    /// </summary>
    public void ScrollFromOrigin(IWebElement element, int deltaX, int deltaY)
    {
        var origin = new WheelInputDevice.ScrollOrigin
        {
            Element = element,
            XOffset = 0,
            YOffset = 0
        };
        
        Actions.ScrollFromOrigin(origin, deltaX, deltaY).Perform();
    }
    
    // ==================== CHAIN ACTIONS ====================
    
    /// <summary>
    /// Build and perform action chain
    /// </summary>
    public void PerformActionChain(Action<Actions> actionBuilder)
    {
        var actions = new Actions(_driver);
        actionBuilder(actions);
        actions.Perform();
    }
    
    /// <summary>
    /// Example: Complex interaction chain
    /// </summary>
    public void ComplexInteraction(IWebElement menu, IWebElement submenu, IWebElement item)
    {
        Actions
            .MoveToElement(menu)
            .Pause(TimeSpan.FromMilliseconds(200))
            .MoveToElement(submenu)
            .Pause(TimeSpan.FromMilliseconds(200))
            .Click(item)
            .Perform();
    }
}
```

### 7.2 JavaScript Helper

```csharp
// Helpers/JavaScriptHelper.cs
using OpenQA.Selenium;

namespace SeleniumAutomation.Core.Helpers;

public class JavaScriptHelper
{
    private readonly IWebDriver _driver;
    private IJavaScriptExecutor JS => (IJavaScriptExecutor)_driver;
    
    public JavaScriptHelper(IWebDriver driver)
    {
        _driver = driver;
    }
    
    // ==================== EXECUTE SCRIPT ====================
    
    public T ExecuteScript<T>(string script, params object[] args)
    {
        return (T)JS.ExecuteScript(script, args);
    }
    
    public void ExecuteScript(string script, params object[] args)
    {
        JS.ExecuteScript(script, args);
    }
    
    public T ExecuteAsyncScript<T>(string script, params object[] args)
    {
        return (T)JS.ExecuteAsyncScript(script, args);
    }
    
    // ==================== ELEMENT INTERACTIONS ====================
    
    /// <summary>
    /// Click element using JavaScript
    /// </summary>
    public void Click(IWebElement element)
    {
        JS.ExecuteScript("arguments[0].click();", element);
    }
    
    /// <summary>
    /// Click element by selector
    /// </summary>
    public void Click(string cssSelector)
    {
        JS.ExecuteScript($"document.querySelector('{cssSelector}').click();");
    }
    
    /// <summary>
    /// Set value using JavaScript
    /// </summary>
    public void SetValue(IWebElement element, string value)
    {
        JS.ExecuteScript($"arguments[0].value = '{value}';", element);
        // Trigger change event
        JS.ExecuteScript("arguments[0].dispatchEvent(new Event('change', { bubbles: true }));", element);
    }
    
    /// <summary>
    /// Get value using JavaScript
    /// </summary>
    public string GetValue(IWebElement element)
    {
        return (string)JS.ExecuteScript("return arguments[0].value;", element);
    }
    
    /// <summary>
    /// Set attribute
    /// </summary>
    public void SetAttribute(IWebElement element, string attribute, string value)
    {
        JS.ExecuteScript($"arguments[0].setAttribute('{attribute}', '{value}');", element);
    }
    
    /// <summary>
    /// Remove attribute
    /// </summary>
    public void RemoveAttribute(IWebElement element, string attribute)
    {
        JS.ExecuteScript($"arguments[0].removeAttribute('{attribute}');", element);
    }
    
    /// <summary>
    /// Get attribute
    /// </summary>
    public string GetAttribute(IWebElement element, string attribute)
    {
        return (string)JS.ExecuteScript($"return arguments[0].getAttribute('{attribute}');", element);
    }
    
    /// <summary>
    /// Set inner HTML
    /// </summary>
    public void SetInnerHtml(IWebElement element, string html)
    {
        JS.ExecuteScript($"arguments[0].innerHTML = '{html}';", element);
    }
    
    /// <summary>
    /// Get inner HTML
    /// </summary>
    public string GetInnerHtml(IWebElement element)
    {
        return (string)JS.ExecuteScript("return arguments[0].innerHTML;", element);
    }
    
    /// <summary>
    /// Get inner text
    /// </summary>
    public string GetInnerText(IWebElement element)
    {
        return (string)JS.ExecuteScript("return arguments[0].innerText;", element);
    }
    
    // ==================== VISIBILITY ====================
    
    /// <summary>
    /// Show element
    /// </summary>
    public void Show(IWebElement element)
    {
        JS.ExecuteScript("arguments[0].style.display = 'block';", element);
    }
    
    /// <summary>
    /// Hide element
    /// </summary>
    public void Hide(IWebElement element)
    {
        JS.ExecuteScript("arguments[0].style.display = 'none';", element);
    }
    
    /// <summary>
    /// Check if element is visible
    /// </summary>
    public bool IsVisible(IWebElement element)
    {
        return (bool)JS.ExecuteScript(@"
            var elem = arguments[0];
            var style = window.getComputedStyle(elem);
            return style.display !== 'none' && 
                   style.visibility !== 'hidden' && 
                   style.opacity !== '0';
        ", element);
    }
    
    /// <summary>
    /// Highlight element (for debugging)
    /// </summary>
    public void Highlight(IWebElement element, string color = "red")
    {
        JS.ExecuteScript($"arguments[0].style.border = '3px solid {color}';", element);
    }
    
    /// <summary>
    /// Remove highlight
    /// </summary>
    public void RemoveHighlight(IWebElement element)
    {
        JS.ExecuteScript("arguments[0].style.border = '';", element);
    }
    
    // ==================== SCROLLING ====================
    
    /// <summary>
    /// Scroll to element
    /// </summary>
    public void ScrollToElement(IWebElement element)
    {
        JS.ExecuteScript("arguments[0].scrollIntoView({behavior: 'smooth', block: 'center'});", element);
    }
    
    /// <summary>
    /// Scroll to top of page
    /// </summary>
    public void ScrollToTop()
    {
        JS.ExecuteScript("window.scrollTo({top: 0, behavior: 'smooth'});");
    }
    
    /// <summary>
    /// Scroll to bottom of page
    /// </summary>
    public void ScrollToBottom()
    {
        JS.ExecuteScript("window.scrollTo({top: document.body.scrollHeight, behavior: 'smooth'});");
    }
    
    /// <summary>
    /// Scroll by pixels
    /// </summary>
    public void ScrollBy(int x, int y)
    {
        JS.ExecuteScript($"window.scrollBy({x}, {y});");
    }
    
    /// <summary>
    /// Get scroll position
    /// </summary>
    public (long X, long Y) GetScrollPosition()
    {
        var x = (long)JS.ExecuteScript("return window.pageXOffset;");
        var y = (long)JS.ExecuteScript("return window.pageYOffset;");
        return (x, y);
    }
    
    // ==================== PAGE STATE ====================
    
    /// <summary>
    /// Get document ready state
    /// </summary>
    public string GetReadyState()
    {
        return (string)JS.ExecuteScript("return document.readyState;");
    }
    
    /// <summary>
    /// Check if document is ready
    /// </summary>
    public bool IsDocumentReady()
    {
        return GetReadyState() == "complete";
    }
    
    /// <summary>
    /// Get page title
    /// </summary>
    public string GetTitle()
    {
        return (string)JS.ExecuteScript("return document.title;");
    }
    
    /// <summary>
    /// Get current URL
    /// </summary>
    public string GetCurrentUrl()
    {
        return (string)JS.ExecuteScript("return window.location.href;");
    }
    
    /// <summary>
    /// Refresh page
    /// </summary>
    public void Refresh()
    {
        JS.ExecuteScript("location.reload();");
    }
    
    /// <summary>
    /// Navigate to URL
    /// </summary>
    public void NavigateTo(string url)
    {
        JS.ExecuteScript($"window.location.href = '{url}';");
    }
    
    // ==================== LOCAL STORAGE ====================
    
    /// <summary>
    /// Set local storage item
    /// </summary>
    public void SetLocalStorageItem(string key, string value)
    {
        JS.ExecuteScript($"localStorage.setItem('{key}', '{value}');");
    }
    
    /// <summary>
    /// Get local storage item
    /// </summary>
    public string? GetLocalStorageItem(string key)
    {
        return (string?)JS.ExecuteScript($"return localStorage.getItem('{key}');");
    }
    
    /// <summary>
    /// Remove local storage item
    /// </summary>
    public void RemoveLocalStorageItem(string key)
    {
        JS.ExecuteScript($"localStorage.removeItem('{key}');");
    }
    
    /// <summary>
    /// Clear local storage
    /// </summary>
    public void ClearLocalStorage()
    {
        JS.ExecuteScript("localStorage.clear();");
    }
    
    // ==================== SESSION STORAGE ====================
    
    public void SetSessionStorageItem(string key, string value)
    {
        JS.ExecuteScript($"sessionStorage.setItem('{key}', '{value}');");
    }
    
    public string? GetSessionStorageItem(string key)
    {
        return (string?)JS.ExecuteScript($"return sessionStorage.getItem('{key}');");
    }
    
    public void ClearSessionStorage()
    {
        JS.ExecuteScript("sessionStorage.clear();");
    }
    
    // ==================== EVENTS ====================
    
    /// <summary>
    /// Trigger event on element
    /// </summary>
    public void TriggerEvent(IWebElement element, string eventName)
    {
        JS.ExecuteScript($@"
            var event = new Event('{eventName}', {{ bubbles: true }});
            arguments[0].dispatchEvent(event);
        ", element);
    }
    
    /// <summary>
    /// Trigger change event
    /// </summary>
    public void TriggerChange(IWebElement element)
    {
        TriggerEvent(element, "change");
    }
    
    /// <summary>
    /// Trigger input event
    /// </summary>
    public void TriggerInput(IWebElement element)
    {
        TriggerEvent(element, "input");
    }
    
    /// <summary>
    /// Trigger blur event
    /// </summary>
    public void TriggerBlur(IWebElement element)
    {
        TriggerEvent(element, "blur");
    }
    
    /// <summary>
    /// Trigger focus event
    /// </summary>
    public void TriggerFocus(IWebElement element)
    {
        TriggerEvent(element, "focus");
    }
}
```

---

## 8. Test Framework Integration

### 8.1 NUnit Test Base

```csharp
// Base/TestBase.cs
using NUnit.Framework;
using NUnit.Framework.Interfaces;
using OpenQA.Selenium;
using SeleniumAutomation.Core.Drivers;
using SeleniumAutomation.Core.Configuration;
using SeleniumAutomation.Core.Helpers;
using SeleniumAutomation.Core.Reporting;

namespace SeleniumAutomation.Tests.Base;

[TestFixture]
public abstract class TestBase
{
    protected IWebDriver Driver { get; private set; } = null!;
    protected TestSettings Settings { get; private set; } = null!;
    protected WaitHelper Wait { get; private set; } = null!;
    protected ActionsHelper Actions { get; private set; } = null!;
    protected JavaScriptHelper JavaScript { get; private set; } = null!;
    protected ScreenshotHelper Screenshot { get; private set; } = null!;
    
    [OneTimeSetUp]
    public virtual void OneTimeSetUp()
    {
        // Load configuration
        Settings = ConfigurationManager.LoadSettings();
        
        // Initialize reporting
        ExtentReportManager.Initialize(Settings.ReportPath);
    }
    
    [SetUp]
    public virtual void SetUp()
    {
        // Create test in report
        ExtentReportManager.CreateTest(TestContext.CurrentContext.Test.Name);
        
        // Initialize driver
        var browserType = Enum.Parse<BrowserType>(Settings.Browser, true);
        Driver = DriverFactory.CreateDriver(browserType, Settings.Headless);
        
        // Configure timeouts
        Driver.Manage().Timeouts().ImplicitWait = TimeSpan.FromSeconds(Settings.ImplicitWaitSeconds);
        Driver.Manage().Timeouts().PageLoad = TimeSpan.FromSeconds(Settings.PageLoadTimeoutSeconds);
        
        // Maximize window
        Driver.Manage().Window.Maximize();
        
        // Initialize helpers
        Wait = new WaitHelper(Driver, Settings.ExplicitWaitSeconds);
        Actions = new ActionsHelper(Driver);
        JavaScript = new JavaScriptHelper(Driver);
        Screenshot = new ScreenshotHelper(Driver, Settings.ScreenshotPath);
        
        // Log test start
        LogInfo($"Starting test: {TestContext.CurrentContext.Test.Name}");
    }
    
    [TearDown]
    public virtual void TearDown()
    {
        var outcome = TestContext.CurrentContext.Result.Outcome.Status;
        var testName = TestContext.CurrentContext.Test.Name;
        
        try
        {
            // Handle test result
            switch (outcome)
            {
                case TestStatus.Failed:
                    LogError($"Test FAILED: {testName}");
                    LogError(TestContext.CurrentContext.Result.Message ?? "No message");
                    
                    // Take screenshot on failure
                    if (Settings.ScreenshotOnFailure)
                    {
                        var screenshotPath = Screenshot.TakeScreenshot($"FAIL_{testName}");
                        ExtentReportManager.AddScreenshot(screenshotPath);
                    }
                    
                    ExtentReportManager.LogFail(
                        TestContext.CurrentContext.Result.Message ?? "Test failed"
                    );
                    break;
                    
                case TestStatus.Passed:
                    LogInfo($"Test PASSED: {testName}");
                    ExtentReportManager.LogPass("Test passed successfully");
                    break;
                    
                case TestStatus.Skipped:
                    LogWarning($"Test SKIPPED: {testName}");
                    ExtentReportManager.LogWarning("Test was skipped");
                    break;
            }
        }
        finally
        {
            // Quit driver
            DriverFactory.QuitDriver();
        }
    }
    
    [OneTimeTearDown]
    public virtual void OneTimeTearDown()
    {
        // Flush reports
        ExtentReportManager.Flush();
    }
    
    // ==================== HELPER METHODS ====================
    
    protected void NavigateTo(string url)
    {
        var fullUrl = url.StartsWith("http") ? url : Settings.BaseUrl + url;
        Driver.Navigate().GoToUrl(fullUrl);
        Wait.WaitForDocumentReady();
        LogInfo($"Navigated to: {fullUrl}");
    }
    
    protected void NavigateToBaseUrl()
    {
        Driver.Navigate().GoToUrl(Settings.BaseUrl);
        Wait.WaitForDocumentReady();
        LogInfo($"Navigated to base URL: {Settings.BaseUrl}");
    }
    
    protected void RefreshPage()
    {
        Driver.Navigate().Refresh();
        Wait.WaitForDocumentReady();
        LogInfo("Page refreshed");
    }
    
    // ==================== LOGGING METHODS ====================
    
    protected void LogInfo(string message)
    {
        TestContext.WriteLine($"[INFO] {DateTime.Now:HH:mm:ss} - {message}");
        ExtentReportManager.LogInfo(message);
    }
    
    protected void LogWarning(string message)
    {
        TestContext.WriteLine($"[WARN] {DateTime.Now:HH:mm:ss} - {message}");
        ExtentReportManager.LogWarning(message);
    }
    
    protected void LogError(string message)
    {
        TestContext.WriteLine($"[ERROR] {DateTime.Now:HH:mm:ss} - {message}");
        ExtentReportManager.LogError(message);
    }
    
    protected void LogStep(string stepDescription)
    {
        TestContext.WriteLine($"[STEP] {DateTime.Now:HH:mm:ss} - {stepDescription}");
        ExtentReportManager.LogInfo($"STEP: {stepDescription}");
    }
}
```

### 8.2 Screenshot Helper

```csharp
// Helpers/ScreenshotHelper.cs
using OpenQA.Selenium;

namespace SeleniumAutomation.Core.Helpers;

public class ScreenshotHelper
{
    private readonly IWebDriver _driver;
    private readonly string _screenshotPath;
    
    public ScreenshotHelper(IWebDriver driver, string screenshotPath)
    {
        _driver = driver;
        _screenshotPath = screenshotPath;
        
        // Ensure directory exists
        Directory.CreateDirectory(_screenshotPath);
    }
    
    /// <summary>
    /// Take screenshot and save to file
    /// </summary>
    public string TakeScreenshot(string fileName)
    {
        var timestamp = DateTime.Now.ToString("yyyyMMdd_HHmmss");
        var sanitizedFileName = SanitizeFileName(fileName);
        var fullPath = Path.Combine(_screenshotPath, $"{sanitizedFileName}_{timestamp}.png");
        
        var screenshot = ((ITakesScreenshot)_driver).GetScreenshot();
        screenshot.SaveAsFile(fullPath);
        
        return fullPath;
    }
    
    /// <summary>
    /// Take screenshot of specific element
    /// </summary>
    public string TakeElementScreenshot(IWebElement element, string fileName)
    {
        var timestamp = DateTime.Now.ToString("yyyyMMdd_HHmmss");
        var sanitizedFileName = SanitizeFileName(fileName);
        var fullPath = Path.Combine(_screenshotPath, $"{sanitizedFileName}_{timestamp}.png");
        
        var screenshot = ((ITakesScreenshot)element).GetScreenshot();
        screenshot.SaveAsFile(fullPath);
        
        return fullPath;
    }
    
    /// <summary>
    /// Get screenshot as Base64 string
    /// </summary>
    public string GetScreenshotAsBase64()
    {
        var screenshot = ((ITakesScreenshot)_driver).GetScreenshot();
        return screenshot.AsBase64EncodedString;
    }
    
    /// <summary>
    /// Get screenshot as byte array
    /// </summary>
    public byte[] GetScreenshotAsBytes()
    {
        var screenshot = ((ITakesScreenshot)_driver).GetScreenshot();
        return screenshot.AsByteArray;
    }
    
    private string SanitizeFileName(string fileName)
    {
        var invalidChars = Path.GetInvalidFileNameChars();
        return string.Join("_", fileName.Split(invalidChars, StringSplitOptions.RemoveEmptyEntries));
    }
}
```

### 8.3 Test Examples

```csharp
// Tests/LoginTests.cs
using NUnit.Framework;
using FluentAssertions;
using SeleniumAutomation.Tests.Base;
using SeleniumAutomation.Tests.Pages;

namespace SeleniumAutomation.Tests.Tests;

[TestFixture]
[Category("Login")]
[Description("Login functionality tests")]
public class LoginTests : TestBase
{
    private LoginPage _loginPage = null!;
    
    [SetUp]
    public override void SetUp()
    {
        base.SetUp();
        _loginPage = new LoginPage(Driver);
        _loginPage.NavigateTo(Settings.BaseUrl);
    }
    
    [Test]
    [Description("Verify successful login with valid credentials")]
    [Category("Smoke")]
    [Category("Critical")]
    public void Login_WithValidCredentials_ShouldSucceed()
    {
        // Arrange
        LogStep("Navigate to login page");
        _loginPage.IsLoaded().Should().BeTrue("Login page should be loaded");
        
        // Act
        LogStep("Enter valid credentials and login");
        var homePage = _loginPage.LoginAs(
            Settings.Credentials.Username,
            Settings.Credentials.Password
        );
        
        // Assert
        LogStep("Verify successful login");
        homePage.IsLoaded().Should().BeTrue("Home page should be loaded after login");
        homePage.GetWelcomeMessage().Should().Contain("Welcome");
        Driver.Url.Should().Contain("/home");
    }
    
    [Test]
    [Description("Verify error message with invalid credentials")]
    [Category("Negative")]
    public void Login_WithInvalidCredentials_ShouldShowError()
    {
        // Arrange
        var invalidUsername = "invalid@email.com";
        var invalidPassword = "wrongpassword";
        
        // Act
        LogStep("Attempt login with invalid credentials");
        _loginPage.LoginExpectingError(invalidUsername, invalidPassword);
        
        // Assert
        LogStep("Verify error message is displayed");
        _loginPage.IsErrorMessageDisplayed().Should().BeTrue("Error message should be displayed");
        _loginPage.GetErrorMessage().Should().Contain("Invalid credentials");
    }
    
    [Test]
    [Description("Verify validation errors for empty fields")]
    [Category("Validation")]
    public void Login_WithEmptyFields_ShouldShowValidationErrors()
    {
        // Act
        LogStep("Click login without entering credentials");
        _loginPage.ClickLoginButton();
        
        // Assert
        LogStep("Verify validation errors");
        _loginPage.GetUsernameError().Should().NotBeEmpty("Username error should be shown");
        _loginPage.GetPasswordError().Should().NotBeEmpty("Password error should be shown");
    }
    
    [Test]
    [Description("Verify remember me checkbox functionality")]
    [Category("Functional")]
    public void Login_WithRememberMe_ShouldPersistSession()
    {
        // Act
        LogStep("Login with remember me checked");
        var homePage = _loginPage.LoginWithRememberMe(
            Settings.Credentials.Username,
            Settings.Credentials.Password
        );
        
        // Assert
        LogStep("Verify login successful");
        homePage.IsLoaded().Should().BeTrue();
        
        // Additional verification for session persistence can be added
    }
    
    [Test]
    [TestCase("user1@email.com", "password1", TestName = "Login_User1")]
    [TestCase("user2@email.com", "password2", TestName = "Login_User2")]
    [TestCase("admin@email.com", "adminpass", TestName = "Login_Admin")]
    [Description("Verify login with multiple users")]
    [Category("DataDriven")]
    public void Login_WithMultipleUsers_ShouldSucceed(string username, string password)
    {
        // Act
        LogStep($"Login as {username}");
        var homePage = _loginPage.LoginAs(username, password);
        
        // Assert
        LogStep("Verify login successful");
        homePage.IsLoaded().Should().BeTrue($"Login should succeed for {username}");
    }
}
```

---

## 9. Data-Driven Testing

### 9.1 Test Data Sources

```csharp
// TestData/TestDataProvider.cs
using System.Text.Json;
using CsvHelper;
using CsvHelper.Configuration;
using System.Globalization;

namespace SeleniumAutomation.Tests.TestData;

public static class TestDataProvider
{
    private static readonly string TestDataPath = 
        Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "TestData");
    
    // ==================== JSON DATA ====================
    
    public static T LoadFromJson<T>(string fileName)
    {
        var filePath = Path.Combine(TestDataPath, fileName);
        var json = File.ReadAllText(filePath);
        return JsonSerializer.Deserialize<T>(json)!;
    }
    
    public static IEnumerable<T> LoadListFromJson<T>(string fileName)
    {
        var filePath = Path.Combine(TestDataPath, fileName);
        var json = File.ReadAllText(filePath);
        return JsonSerializer.Deserialize<IEnumerable<T>>(json)!;
    }
    
    // ==================== CSV DATA ====================
    
    public static IEnumerable<T> LoadFromCsv<T>(string fileName)
    {
        var filePath = Path.Combine(TestDataPath, fileName);
        
        using var reader = new StreamReader(filePath);
        using var csv = new CsvReader(reader, new CsvConfiguration(CultureInfo.InvariantCulture)
        {
            HasHeaderRecord = true,
            TrimOptions = TrimOptions.Trim
        });
        
        return csv.GetRecords<T>().ToList();
    }
    
    // ==================== EXCEL DATA ====================
    
    // Note: Requires EPPlus or similar package
    // public static IEnumerable<T> LoadFromExcel<T>(string fileName, string sheetName)
    // {
    //     // Implementation using EPPlus
    // }
}

// ==================== DATA MODELS ====================

public record LoginCredentials(string Username, string Password, bool ShouldSucceed, string ExpectedMessage);

public record UserData(string FirstName, string LastName, string Email, string Phone);

public record ProductData(string Name, decimal Price, int Quantity, string Category);
```

```json
// TestData/users.json
[
  {
    "Username": "user1@email.com",
    "Password": "Password123!",
    "ShouldSucceed": true,
    "ExpectedMessage": "Welcome"
  },
  {
    "Username": "invalid@email.com",
    "Password": "wrongpass",
    "ShouldSucceed": false,
    "ExpectedMessage": "Invalid credentials"
  },
  {
    "Username": "locked@email.com",
    "Password": "Password123!",
    "ShouldSucceed": false,
    "ExpectedMessage": "Account locked"
  }
]
```

```csv
// TestData/products.csv
Name,Price,Quantity,Category
Laptop,999.99,5,Electronics
Mouse,29.99,50,Electronics
Keyboard,79.99,30,Electronics
Desk Chair,199.99,10,Furniture
Monitor,349.99,15,Electronics
```

### 9.2 Data-Driven Test Examples

```csharp
// Tests/DataDrivenTests.cs
using NUnit.Framework;
using FluentAssertions;
using SeleniumAutomation.Tests.Base;
using SeleniumAutomation.Tests.TestData;
using SeleniumAutomation.Tests.Pages;

namespace SeleniumAutomation.Tests.Tests;

[TestFixture]
[Category("DataDriven")]
public class DataDrivenTests : TestBase
{
    // ==================== JSON DATA SOURCE ====================
    
    private static IEnumerable<TestCaseData> LoginTestData()
    {
        var testData = TestDataProvider.LoadListFromJson<LoginCredentials>("users.json");
        
        foreach (var data in testData)
        {
            yield return new TestCaseData(data.Username, data.Password, data.ShouldSucceed, data.ExpectedMessage)
                .SetName($"Login_{data.Username.Split('@')[0]}");
        }
    }
    
    [Test]
    [TestCaseSource(nameof(LoginTestData))]
    public void Login_WithTestData_ShouldValidateCorrectly(
        string username, 
        string password, 
        bool shouldSucceed, 
        string expectedMessage)
    {
        // Arrange
        var loginPage = new LoginPage(Driver);
        loginPage.NavigateTo(Settings.BaseUrl);
        
        // Act
        if (shouldSucceed)
        {
            var homePage = loginPage.LoginAs(username, password);
            
            // Assert
            homePage.IsLoaded().Should().BeTrue();
            homePage.GetWelcomeMessage().Should().Contain(expectedMessage);
        }
        else
        {
            loginPage.LoginExpectingError(username, password);
            
            // Assert
            loginPage.GetErrorMessage().Should().Contain(expectedMessage);
        }
    }
    
    // ==================== CSV DATA SOURCE ====================
    
    private static IEnumerable<TestCaseData> ProductTestData()
    {
        var products = TestDataProvider.LoadFromCsv<ProductData>("products.csv");
        
        foreach (var product in products)
        {
            yield return new TestCaseData(product)
                .SetName($"Product_{product.Name.Replace(" ", "_")}");
        }
    }
    
    [Test]
    [TestCaseSource(nameof(ProductTestData))]
    public void Search_ForProduct_ShouldFindCorrectItem(ProductData product)
    {
        // Arrange
        NavigateTo("/products");
        var productsPage = new ProductsPage(Driver);
        
        // Act
        LogStep($"Search for product: {product.Name}");
        productsPage.SearchFor(product.Name);
        
        // Assert
        var foundProduct = productsPage.GetFirstSearchResult();
        foundProduct.Name.Should().Contain(product.Name);
        foundProduct.Price.Should().Be(product.Price);
    }
    
    // ==================== INLINE TEST CASES ====================
    
    [Test]
    [TestCase("admin@test.com", "Admin123!", "Admin Dashboard")]
    [TestCase("user@test.com", "User123!", "User Dashboard")]
    [TestCase("guest@test.com", "Guest123!", "Guest Dashboard")]
    public void Login_DifferentRoles_ShouldRedirectCorrectly(
        string email, 
        string password, 
        string expectedDashboard)
    {
        // Arrange
        var loginPage = new LoginPage(Driver);
        loginPage.NavigateTo(Settings.BaseUrl);
        
        // Act
        LogStep($"Login as {email}");
        loginPage.LoginAs(email, password);
        
        // Assert
        LogStep($"Verify redirect to {expectedDashboard}");
        Driver.Title.Should().Contain(expectedDashboard);
    }
    
    // ==================== FAKER DATA (RANDOM) ====================
    
    [Test]
    [Repeat(3)]
    public void Registration_WithRandomData_ShouldSucceed()
    {
        // Arrange
        var faker = new Bogus.Faker();
        var userData = new UserData(
            FirstName: faker.Name.FirstName(),
            LastName: faker.Name.LastName(),
            Email: faker.Internet.Email(),
            Phone: faker.Phone.PhoneNumber()
        );
        
        var registrationPage = new RegistrationPage(Driver);
        registrationPage.NavigateTo(Settings.BaseUrl);
        
        // Act
        LogStep($"Register user: {userData.Email}");
        registrationPage.RegisterUser(userData);
        
        // Assert
        registrationPage.IsRegistrationSuccessful().Should().BeTrue();
    }
}
```

---

## 10. Cross-Browser Testing

### 10.1 Browser Configuration

```csharp
// Tests/CrossBrowser/BrowserTests.cs
using NUnit.Framework;
using SeleniumAutomation.Tests.Base;
using SeleniumAutomation.Core.Drivers;

namespace SeleniumAutomation.Tests.CrossBrowser;

[TestFixture(BrowserType.Chrome)]
[TestFixture(BrowserType.Firefox)]
[TestFixture(BrowserType.Edge)]
[Category("CrossBrowser")]
public class CrossBrowserTests : TestBase
{
    private readonly BrowserType _browserType;
    
    public CrossBrowserTests(BrowserType browserType)
    {
        _browserType = browserType;
    }
    
    [SetUp]
    public override void SetUp()
    {
        // Override browser type from fixture
        Driver = DriverFactory.CreateDriver(_browserType, Settings.Headless);
        Driver.Manage().Window.Maximize();
        
        // Initialize helpers
        Wait = new WaitHelper(Driver, Settings.ExplicitWaitSeconds);
    }
    
    [Test]
    public void HomePage_ShouldLoadCorrectly()
    {
        // Arrange
        NavigateTo("/");
        
        // Assert
        Driver.Title.Should().NotBeEmpty();
        Driver.Url.Should().Contain(Settings.BaseUrl);
    }
    
    [Test]
    public void Login_ShouldWorkAcrossBrowsers()
    {
        // Arrange
        var loginPage = new LoginPage(Driver);
        loginPage.NavigateTo(Settings.BaseUrl);
        
        // Act
        var homePage = loginPage.LoginAs(
            Settings.Credentials.Username,
            Settings.Credentials.Password
        );
        
        // Assert
        homePage.IsLoaded().Should().BeTrue($"Login should work in {_browserType}");
    }
}
```

### 10.2 Browser Capabilities

```csharp
// Drivers/BrowserCapabilities.cs
using OpenQA.Selenium.Chrome;
using OpenQA.Selenium.Firefox;
using OpenQA.Selenium.Edge;

namespace SeleniumAutomation.Core.Drivers;

public static class BrowserCapabilities
{
    public static ChromeOptions GetChromeOptions(bool headless = false, bool mobile = false)
    {
        var options = new ChromeOptions();
        
        // Common options
        options.AddArgument("--start-maximized");
        options.AddArgument("--disable-notifications");
        options.AddArgument("--disable-popup-blocking");
        options.AddArgument("--no-sandbox");
        options.AddArgument("--disable-dev-shm-usage");
        options.AddArgument("--disable-gpu");
        options.AddArgument("--ignore-certificate-errors");
        
        if (headless)
        {
            options.AddArgument("--headless=new");
            options.AddArgument("--window-size=1920,1080");
        }
        
        if (mobile)
        {
            options.EnableMobileEmulation("iPhone 12 Pro");
        }
        
        // Logging
        options.SetLoggingPreference(LogType.Browser, LogLevel.Warning);
        
        return options;
    }
    
    public static FirefoxOptions GetFirefoxOptions(bool headless = false)
    {
        var options = new FirefoxOptions();
        
        options.AddArgument("--width=1920");
        options.AddArgument("--height=1080");
        
        if (headless)
        {
            options.AddArgument("--headless");
        }
        
        // Preferences
        options.SetPreference("browser.download.folderList", 2);
        options.SetPreference("browser.helperApps.neverAsk.saveToDisk",
            "application/pdf,application/octet-stream,text/csv,application/vnd.ms-excel");
        
        return options;
    }
    
    public static EdgeOptions GetEdgeOptions(bool headless = false)
    {
        var options = new EdgeOptions();
        
        options.AddArgument("--start-maximized");
        options.AddArgument("--disable-notifications");
        
        if (headless)
        {
            options.AddArgument("--headless=new");
            options.AddArgument("--window-size=1920,1080");
        }
        
        return options;
    }
    
    // Mobile emulation
    public static ChromeOptions GetMobileEmulation(string deviceName)
    {
        var options = new ChromeOptions();
        options.EnableMobileEmulation(deviceName);
        return options;
    }
    
    // Common device names:
    // "iPhone 12 Pro", "iPhone SE", "Pixel 5", "Galaxy S20", "iPad Pro"
}
```

---

## 11. Parallel Execution

### 11.1 NUnit Parallel Configuration

```csharp
// AssemblyInfo.cs or in test project
[assembly: Parallelizable(ParallelScope.Fixtures)]
[assembly: LevelOfParallelism(4)]
```

```csharp
// Base/ParallelTestBase.cs
using NUnit.Framework;
using OpenQA.Selenium;
using SeleniumAutomation.Core.Drivers;

namespace SeleniumAutomation.Tests.Base;

[TestFixture]
[Parallelizable(ParallelScope.Self)]
public abstract class ParallelTestBase
{
    // Thread-safe driver instance
    private static readonly ThreadLocal<IWebDriver> ThreadDriver = new();
    
    protected IWebDriver Driver
    {
        get => ThreadDriver.Value!;
        private set => ThreadDriver.Value = value;
    }
    
    [SetUp]
    public virtual void SetUp()
    {
        Driver = DriverFactory.CreateDriver(BrowserType.Chrome, headless: true);
        Driver.Manage().Window.Maximize();
    }
    
    [TearDown]
    public virtual void TearDown()
    {
        Driver?.Quit();
        Driver?.Dispose();
    }
}
```

### 11.2 Parallel Test Examples

```csharp
// Tests/ParallelTests.cs
using NUnit.Framework;
using SeleniumAutomation.Tests.Base;

namespace SeleniumAutomation.Tests.Parallel;

[TestFixture]
[Parallelizable(ParallelScope.All)]
[Category("Parallel")]
public class ParallelTests : ParallelTestBase
{
    [Test]
    public void Test1_NavigateToHome()
    {
        Driver.Navigate().GoToUrl("https://example.com");
        Assert.That(Driver.Title, Is.Not.Empty);
        TestContext.WriteLine($"Test1 running on thread: {Thread.CurrentThread.ManagedThreadId}");
    }
    
    [Test]
    public void Test2_NavigateToAbout()
    {
        Driver.Navigate().GoToUrl("https://example.com/about");
        Assert.That(Driver.Url, Does.Contain("about"));
        TestContext.WriteLine($"Test2 running on thread: {Thread.CurrentThread.ManagedThreadId}");
    }
    
    [Test]
    public void Test3_NavigateToContact()
    {
        Driver.Navigate().GoToUrl("https://example.com/contact");
        Assert.That(Driver.Url, Does.Contain("contact"));
        TestContext.WriteLine($"Test3 running on thread: {Thread.CurrentThread.ManagedThreadId}");
    }
    
    [Test]
    public void Test4_NavigateToProducts()
    {
        Driver.Navigate().GoToUrl("https://example.com/products");
        Assert.That(Driver.Url, Does.Contain("products"));
        TestContext.WriteLine($"Test4 running on thread: {Thread.CurrentThread.ManagedThreadId}");
    }
}
```

---

## 12. Reporting & Logging

### 12.1 Extent Reports

```csharp
// Reporting/ExtentReportManager.cs
using AventStack.ExtentReports;
using AventStack.ExtentReports.Reporter;
using AventStack.ExtentReports.Reporter.Config;

namespace SeleniumAutomation.Core.Reporting;

public static class ExtentReportManager
{
    private static ExtentReports? _extent;
    private static readonly ThreadLocal<ExtentTest> _test = new();
    
    private static ExtentReports Extent => _extent 
        ?? throw new InvalidOperationException("ExtentReports not initialized");
    
    public static void Initialize(string reportPath)
    {
        if (_extent != null) return;
        
        Directory.CreateDirectory(reportPath);
        
        var reportFile = Path.Combine(
            reportPath, 
            $"TestReport_{DateTime.Now:yyyyMMdd_HHmmss}.html"
        );
        
        var sparkReporter = new ExtentSparkReporter(reportFile)
        {
            Config =
            {
                DocumentTitle = "Selenium Test Report",
                ReportName = "Automation Test Results",
                Theme = Theme.Standard,
                Encoding = "UTF-8"
            }
        };
        
        _extent = new ExtentReports();
        _extent.AttachReporter(sparkReporter);
        
        // Add system info
        _extent.AddSystemInfo("OS", Environment.OSVersion.ToString());
        _extent.AddSystemInfo("Machine", Environment.MachineName);
        _extent.AddSystemInfo(".NET Version", Environment.Version.ToString());
        _extent.AddSystemInfo("User", Environment.UserName);
    }
    
    public static void CreateTest(string testName, string? description = null)
    {
        var test = Extent.CreateTest(testName, description);
        _test.Value = test;
    }
    
    public static void LogInfo(string message)
    {
        _test.Value?.Info(message);
    }
    
    public static void LogPass(string message)
    {
        _test.Value?.Pass(message);
    }
    
    public static void LogFail(string message)
    {
        _test.Value?.Fail(message);
    }
    
    public static void LogWarning(string message)
    {
        _test.Value?.Warning(message);
    }
    
    public static void LogError(string message)
    {
        _test.Value?.Error(message);
    }
    
    public static void LogSkip(string message)
    {
        _test.Value?.Skip(message);
    }
    
    public static void AddScreenshot(string screenshotPath)
    {
        if (File.Exists(screenshotPath))
        {
            _test.Value?.AddScreenCaptureFromPath(screenshotPath);
        }
    }
    
    public static void AddScreenshotBase64(string base64)
    {
        _test.Value?.AddScreenCaptureFromBase64String(base64);
    }
    
    public static void AssignCategory(params string[] categories)
    {
        _test.Value?.AssignCategory(categories);
    }
    
    public static void AssignAuthor(string author)
    {
        _test.Value?.AssignAuthor(author);
    }
    
    public static void AssignDevice(string device)
    {
        _test.Value?.AssignDevice(device);
    }
    
    public static void Flush()
    {
        _extent?.Flush();
    }
}
```

### 12.2 Logging with Serilog

```csharp
// Logging/TestLogger.cs
using Serilog;
using Serilog.Events;

namespace SeleniumAutomation.Core.Logging;

public static class TestLogger
{
    private static ILogger? _logger;
    
    public static ILogger Logger => _logger 
        ?? throw new InvalidOperationException("Logger not initialized");
    
    public static void Initialize(string logPath)
    {
        Directory.CreateDirectory(logPath);
        
        var logFile = Path.Combine(logPath, $"TestLog_{DateTime.Now:yyyyMMdd}.log");
        
        _logger = new LoggerConfiguration()
            .MinimumLevel.Debug()
            .WriteTo.Console(
                outputTemplate: "[{Timestamp:HH:mm:ss} {Level:u3}] {Message:lj}{NewLine}{Exception}"
            )
            .WriteTo.File(
                logFile,
                rollingInterval: RollingInterval.Day,
                outputTemplate: "{Timestamp:yyyy-MM-dd HH:mm:ss.fff} [{Level:u3}] {Message:lj}{NewLine}{Exception}"
            )
            .Enrich.WithThreadId()
            .Enrich.WithMachineName()
            .CreateLogger();
    }
    
    public static void Info(string message) => Logger.Information(message);
    public static void Debug(string message) => Logger.Debug(message);
    public static void Warning(string message) => Logger.Warning(message);
    public static void Error(string message) => Logger.Error(message);
    public static void Error(Exception ex, string message) => Logger.Error(ex, message);
    
    public static void CloseAndFlush() => Log.CloseAndFlush();
}
```

---

## 13. CI/CD Integration

### 13.1 GitHub Actions

```yaml
# .github/workflows/selenium-tests.yml
name: Selenium Tests

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]
  schedule:
    - cron: '0 6 * * *'  # Daily at 6 AM

jobs:
  test:
    runs-on: ubuntu-latest
    
    strategy:
      matrix:
        browser: [chrome, firefox, edge]
      fail-fast: false
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Setup .NET
      uses: actions/setup-dotnet@v4
      with:
        dotnet-version: '8.0.x'
    
    - name: Setup Chrome
      if: matrix.browser == 'chrome'
      uses: browser-actions/setup-chrome@latest
    
    - name: Setup Firefox
      if: matrix.browser == 'firefox'
      uses: browser-actions/setup-firefox@latest
    
    - name: Setup Edge
      if: matrix.browser == 'edge'
      uses: browser-actions/setup-edge@latest
    
    - name: Restore dependencies
      run: dotnet restore
    
    - name: Build
      run: dotnet build --no-restore
    
    - name: Run Tests
      run: |
        dotnet test \
          --no-build \
          --verbosity normal \
          --logger "trx;LogFileName=test-results.trx" \
          --results-directory ./TestResults \
          -- NUnit.NumberOfTestWorkers=4
      env:
        BROWSER: ${{ matrix.browser }}
        HEADLESS: true
    
    - name: Upload Test Results
      uses: actions/upload-artifact@v4
      if: always()
      with:
        name: test-results-${{ matrix.browser }}
        path: |
          ./TestResults/
          ./Reports/
          ./Screenshots/
    
    - name: Publish Test Report
      uses: dorny/test-reporter@v1
      if: always()
      with:
        name: Test Results - ${{ matrix.browser }}
        path: './TestResults/*.trx'
        reporter: dotnet-trx
```

### 13.2 Azure DevOps Pipeline

```yaml
# azure-pipelines.yml
trigger:
  branches:
    include:
      - main
      - develop

pool:
  vmImage: 'ubuntu-latest'

variables:
  buildConfiguration: 'Release'
  dotnetVersion: '8.0.x'

stages:
- stage: Build
  jobs:
  - job: BuildJob
    steps:
    - task: UseDotNet@2
      inputs:
        packageType: 'sdk'
        version: '$(dotnetVersion)'
    
    - task: DotNetCoreCLI@2
      displayName: 'Restore'
      inputs:
        command: 'restore'
        projects: '**/*.csproj'
    
    - task: DotNetCoreCLI@2
      displayName: 'Build'
      inputs:
        command: 'build'
        projects: '**/*.csproj'
        arguments: '--configuration $(buildConfiguration)'

- stage: Test
  dependsOn: Build
  jobs:
  - job: TestJob
    strategy:
      matrix:
        Chrome:
          browser: 'chrome'
        Firefox:
          browser: 'firefox'
      maxParallel: 2
    
    steps:
    - task: UseDotNet@2
      inputs:
        packageType: 'sdk'
        version: '$(dotnetVersion)'
    
    - script: |
        sudo apt-get update
        sudo apt-get install -y chromium-browser firefox
      displayName: 'Install Browsers'
    
    - task: DotNetCoreCLI@2
      displayName: 'Run Tests'
      inputs:
        command: 'test'
        projects: '**/*Tests.csproj'
        arguments: >
          --configuration $(buildConfiguration)
          --logger trx
          --results-directory $(Build.ArtifactStagingDirectory)/TestResults
      env:
        BROWSER: $(browser)
        HEADLESS: 'true'
    
    - task: PublishTestResults@2
      inputs:
        testResultsFormat: 'VSTest'
        testResultsFiles: '$(Build.ArtifactStagingDirectory)/TestResults/*.trx'
        failTaskOnFailedTests: true
    
    - task: PublishBuildArtifacts@1
      inputs:
        pathtoPublish: '$(Build.ArtifactStagingDirectory)'
        artifactName: 'TestArtifacts-$(browser)'
```

### 13.3 Docker Support

```dockerfile
# Dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Copy csproj and restore
COPY *.sln .
COPY src/**/*.csproj ./src/
COPY tests/**/*.csproj ./tests/
RUN dotnet restore

# Copy everything and build
COPY . .
RUN dotnet build -c Release --no-restore

# Run tests
FROM build AS test
WORKDIR /src/tests/SeleniumAutomation.Tests

# Install Chrome
RUN apt-get update && apt-get install -y \
    wget \
    gnupg \
    && wget -q -O - https://dl.google.com/linux/linux_signing_key.pub | apt-key add - \
    && echo "deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main" >> /etc/apt/sources.list.d/google.list \
    && apt-get update \
    && apt-get install -y google-chrome-stable \
    && rm -rf /var/lib/apt/lists/*

ENV BROWSER=Chrome
ENV HEADLESS=true

ENTRYPOINT ["dotnet", "test", "--no-build", "-c", "Release"]
```

```yaml
# docker-compose.yml
version: '3.8'

services:
  selenium-hub:
    image: selenium/hub:latest
    container_name: selenium-hub
    ports:
      - "4442:4442"
      - "4443:4443"
      - "4444:4444"
  
  chrome:
    image: selenium/node-chrome:latest
    shm_size: 2gb
    depends_on:
      - selenium-hub
    environment:
      - SE_EVENT_BUS_HOST=selenium-hub
      - SE_EVENT_BUS_PUBLISH_PORT=4442
      - SE_EVENT_BUS_SUBSCRIBE_PORT=4443
  
  firefox:
    image: selenium/node-firefox:latest
    shm_size: 2gb
    depends_on:
      - selenium-hub
    environment:
      - SE_EVENT_BUS_HOST=selenium-hub
      - SE_EVENT_BUS_PUBLISH_PORT=4442
      - SE_EVENT_BUS_SUBSCRIBE_PORT=4443
  
  tests:
    build:
      context: .
      dockerfile: Dockerfile
    depends_on:
      - selenium-hub
      - chrome
      - firefox
    environment:
      - GRID_URL=http://selenium-hub:4444/wd/hub
      - BROWSER=Chrome
    volumes:
      - ./TestResults:/app/TestResults
      - ./Reports:/app/Reports
```

---

## 14. Best Practices & Patterns

### 14.1 Best Practices Checklist

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SELENIUM BEST PRACTICES CHECKLIST                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│ PROJECT STRUCTURE                                                            │
│ [✓] Use Page Object Model (POM)                                              │
│ [✓] Separate test data from test logic                                       │
│ [✓] Use configuration files for settings                                     │
│ [✓] Organize tests by feature/functionality                                  │
│ [✓] Use meaningful naming conventions                                        │
│                                                                              │
│ LOCATORS                                                                     │
│ [✓] Prefer data-testid attributes                                            │
│ [✓] Use CSS selectors over XPath when possible                               │
│ [✓] Avoid absolute XPaths                                                    │
│ [✓] Don't rely on auto-generated IDs                                         │
│ [✓] Keep locators in one place (Page classes)                                │
│                                                                              │
│ WAITS                                                                        │
│ [✓] Use explicit waits, avoid implicit waits                                 │
│ [✓] NEVER use Thread.Sleep()                                                 │
│ [✓] Wait for specific conditions, not fixed time                             │
│ [✓] Use appropriate timeout values                                           │
│ [✓] Handle loading states properly                                           │
│                                                                              │
│ TEST DESIGN                                                                  │
│ [✓] Each test should be independent                                          │
│ [✓] Tests should be deterministic                                            │
│ [✓] Clean up test data after tests                                           │
│ [✓] Use assertions with meaningful messages                                  │
│ [✓] Follow AAA pattern (Arrange, Act, Assert)                                │
│                                                                              │
│ ERROR HANDLING                                                               │
│ [✓] Take screenshots on failure                                              │
│ [✓] Log detailed information                                                 │
│ [✓] Handle common exceptions gracefully                                      │
│ [✓] Retry flaky operations when appropriate                                  │
│                                                                              │
│ PERFORMANCE                                                                  │
│ [✓] Run tests in parallel when possible                                      │
│ [✓] Use headless mode in CI/CD                                               │
│ [✓] Minimize unnecessary page loads                                          │
│ [✓] Optimize locator strategies                                              │
│ [✓] Close browser after each test                                            │
│                                                                              │
│ MAINTAINABILITY                                                              │
│ [✓] Keep tests simple and focused                                            │
│ [✓] Avoid code duplication (DRY)                                             │
│ [✓] Use helper methods for common operations                                 │
│ [✓] Document complex logic                                                   │
│ [✓] Review and refactor regularly                                            │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 14.2 Anti-Patterns to Avoid

```csharp
/*
╔══════════════════════════════════════════════════════════════════════════════╗
║                           ANTI-PATTERNS TO AVOID                              ║
╠══════════════════════════════════════════════════════════════════════════════╣
║                                                                               ║
║ 1. HARDCODED WAITS (Thread.Sleep)                                             ║
║    ❌ Bad:                                                                    ║
║    Thread.Sleep(5000);                                                        ║
║    element.Click();                                                           ║
║                                                                               ║
║    ✅ Good:                                                                   ║
║    wait.Until(ExpectedConditions.ElementToBeClickable(locator)).Click();      ║
║                                                                               ║
╠══════════════════════════════════════════════════════════════════════════════╣
║                                                                               ║
║ 2. ABSOLUTE XPATHS                                                            ║
║    ❌ Bad:                                                                    ║
║    By.XPath("/html/body/div[1]/div[2]/form/input[3]")                         ║
║                                                                               ║
║    ✅ Good:                                                                   ║
║    By.CssSelector("[data-testid='email-input']")                              ║
║                                                                               ║
╠══════════════════════════════════════════════════════════════════════════════╣
║                                                                               ║
║ 3. TEST DEPENDENCIES                                                          ║
║    ❌ Bad:                                                                    ║
║    Test2 relies on data created by Test1                                      ║
║                                                                               ║
║    ✅ Good:                                                                   ║
║    Each test creates its own test data                                        ║
║                                                                               ║
╠══════════════════════════════════════════════════════════════════════════════╣
║                                                                               ║
║ 4. HARDCODED CREDENTIALS                                                      ║
║    ❌ Bad:                                                                    ║
║    LoginAs("admin@test.com", "Password123!");                                 ║
║                                                                               ║
║    ✅ Good:                                                                   ║
║    LoginAs(Settings.Credentials.Username, Settings.Credentials.Password);     ║
║                                                                               ║
╠══════════════════════════════════════════════════════════════════════════════╣
║                                                                               ║
║ 5. IGNORING EXCEPTIONS                                                        ║
║    ❌ Bad:                                                                    ║
║    try { element.Click(); } catch { }                                         ║
║                                                                               ║
║    ✅ Good:                                                                   ║
║    try { element.Click(); }                                                   ║
║    catch (ElementClickInterceptedException) { /* handle specifically */ }     ║
║                                                                               ║
╠══════════════════════════════════════════════════════════════════════════════╣
║                                                                               ║
║ 6. MIXING IMPLICIT AND EXPLICIT WAITS                                         ║
║    ❌ Bad:                                                                    ║
║    driver.Manage().Timeouts().ImplicitWait = TimeSpan.FromSeconds(10);        ║
║    var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(10));            ║
║                                                                               ║
║    ✅ Good:                                                                   ║
║    Use only explicit waits                                                    ║
║                                                                               ║
╚══════════════════════════════════════════════════════════════════════════════╝
*/
```

---

## 15. Troubleshooting Guide

### 15.1 Common Issues & Solutions

```csharp
/*
┌─────────────────────────────────────────────────────────────────────────────┐
│                        TROUBLESHOOTING GUIDE                                 │
├─────────────────────────────────────────────────────────────────────────────┤

ISSUE: StaleElementReferenceException
CAUSE: Element is no longer attached to DOM (page refreshed/updated)
SOLUTION:
*/

// Re-find the element before interacting
public IWebElement SafeFindElement(By locator, int maxRetries = 3)
{
    for (int i = 0; i < maxRetries; i++)
    {
        try
        {
            return _driver.FindElement(locator);
        }
        catch (StaleElementReferenceException)
        {
            if (i == maxRetries - 1) throw;
            Thread.Sleep(500);
        }
    }
    throw new NoSuchElementException($"Element not found: {locator}");
}

/*
├─────────────────────────────────────────────────────────────────────────────┤

ISSUE: ElementClickInterceptedException
CAUSE: Another element is covering the target element
SOLUTIONS:
*/

// Solution 1: Scroll element into view
public void SafeClick(By locator)
{
    var element = Wait.WaitForClickable(locator);
    ((IJavaScriptExecutor)_driver).ExecuteScript(
        "arguments[0].scrollIntoView({block: 'center'});", element);
    Thread.Sleep(300); // Brief pause for scroll
    element.Click();
}

// Solution 2: Click with JavaScript
public void ClickWithJS(By locator)
{
    var element = _driver.FindElement(locator);
    ((IJavaScriptExecutor)_driver).ExecuteScript("arguments[0].click();", element);
}

// Solution 3: Wait for overlay to disappear
public void ClickAfterOverlay(By locator, By overlayLocator)
{
    Wait.WaitForInvisible(overlayLocator);
    Wait.WaitForClickable(locator).Click();
}

/*
├─────────────────────────────────────────────────────────────────────────────┤

ISSUE: TimeoutException during waits
CAUSE: Element never appeared or condition never met
SOLUTIONS:
*/

// Solution 1: Increase timeout
var wait = new WebDriverWait(_driver, TimeSpan.FromSeconds(30));

// Solution 2: Check if element exists at all
public bool ElementExists(By locator)
{
    try
    {
        _driver.Manage().Timeouts().ImplicitWait = TimeSpan.Zero;
        return _driver.FindElements(locator).Count > 0;
    }
    finally
    {
        _driver.Manage().Timeouts().ImplicitWait = TimeSpan.FromSeconds(10);
    }
}

// Solution 3: Use different locator strategy

/*
├─────────────────────────────────────────────────────────────────────────────┤

ISSUE: NoSuchWindowException
CAUSE: Window/tab closed or handle invalid
SOLUTION:
*/

public void SwitchToNewWindow()
{
    var currentHandle = _driver.CurrentWindowHandle;
    var allHandles = _driver.WindowHandles;
    
    foreach (var handle in allHandles)
    {
        if (handle != currentHandle)
        {
            _driver.SwitchTo().Window(handle);
            return;
        }
    }
}

/*
├─────────────────────────────────────────────────────────────────────────────┤

ISSUE: WebDriverException: unknown error: session deleted
CAUSE: Browser crashed or was closed unexpectedly
SOLUTION:
*/

public void EnsureDriverAlive()
{
    try
    {
        _ = _driver.Title; // Test if driver is responsive
    }
    catch
    {
        // Recreate driver
        _driver = DriverFactory.CreateDriver(BrowserType.Chrome);
    }
}

/*
└─────────────────────────────────────────────────────────────────────────────┘
*/
```

---

## 16. Quick Reference

### 16.1 Common Commands

```csharp
// ==================== NAVIGATION ====================
driver.Navigate().GoToUrl("https://example.com");
driver.Navigate().Back();
driver.Navigate().Forward();
driver.Navigate().Refresh();

// ==================== FIND ELEMENTS ====================
driver.FindElement(By.Id("id"));
driver.FindElement(By.Name("name"));
driver.FindElement(By.ClassName("class"));
driver.FindElement(By.CssSelector("css"));
driver.FindElement(By.XPath("xpath"));
driver.FindElement(By.LinkText("text"));
driver.FindElements(By.TagName("tag"));

// ==================== ELEMENT INTERACTIONS ====================
element.Click();
element.SendKeys("text");
element.Clear();
element.Submit();
element.GetAttribute("attr");
element.GetCssValue("prop");
element.Text;
element.Enabled;
element.Displayed;
element.Selected;

// ==================== WAITS ====================
var wait = new WebDriverWait(driver, TimeSpan.FromSeconds(10));
wait.Until(ExpectedConditions.ElementIsVisible(locator));
wait.Until(ExpectedConditions.ElementToBeClickable(locator));
wait.Until(ExpectedConditions.InvisibilityOfElementLocated(locator));
wait.Until(ExpectedConditions.TextToBePresentInElementLocated(locator, "text"));

// ==================== ACTIONS ====================
new Actions(driver).MoveToElement(element).Perform();
new Actions(driver).DoubleClick(element).Perform();
new Actions(driver).ContextClick(element).Perform();
new Actions(driver).DragAndDrop(source, target).Perform();
new Actions(driver).SendKeys(Keys.Enter).Perform();

// ==================== JAVASCRIPT ====================
((IJavaScriptExecutor)driver).ExecuteScript("script", args);
((IJavaScriptExecutor)driver).ExecuteScript("arguments[0].click();", element);
((IJavaScriptExecutor)driver).ExecuteScript("return document.readyState;");

// ==================== SCREENSHOTS ====================
((ITakesScreenshot)driver).GetScreenshot().SaveAsFile("path.png");
```

### 16.2 Locator Cheat Sheet

| Locator | Example | When to Use |
|---------|---------|-------------|
| `By.Id` | `By.Id("username")` | Unique ID attribute |
| `By.Name` | `By.Name("email")` | Form elements |
| `By.ClassName` | `By.ClassName("btn-primary")` | Unique class |
| `By.CssSelector` | `By.CssSelector("[data-testid='login']")` | Most cases |
| `By.XPath` | `By.XPath("//button[text()='Submit']")` | Text matching |
| `By.LinkText` | `By.LinkText("Click here")` | Exact link text |
| `By.PartialLinkText` | `By.PartialLinkText("Click")` | Partial link text |
| `By.TagName` | `By.TagName("input")` | Multiple elements |

### 16.3 Expected Conditions

| Condition | Description |
|-----------|-------------|
| `ElementIsVisible` | Element is present and visible |
| `ElementExists` | Element is present in DOM |
| `ElementToBeClickable` | Element is visible and enabled |
| `InvisibilityOfElementLocated` | Element is not visible |
| `TextToBePresentInElement` | Element contains text |
| `TitleContains` | Page title contains string |
| `UrlContains` | URL contains string |
| `AlertIsPresent` | Alert dialog is present |
| `FrameToBeAvailableAndSwitchToIt` | Frame is available |
| `StalenessOf` | Element is no longer in DOM |

---

## 🎯 Summary

This playbook covers comprehensive Selenium with C# automation:

| Section | Key Topics |
|---------|------------|
| **Setup** | Project structure, NuGet packages, configuration |
| **WebDriver** | Driver factory, browser options, basic operations |
| **Locators** | CSS selectors, XPath, best practices |
| **POM** | Base page, page components, fluent design |
| **Waits** | Explicit waits, custom conditions, wait helper |
| **Interactions** | Actions class, JavaScript executor |
| **Testing** | NUnit integration, assertions, test design |
| **Data-Driven** | JSON/CSV sources, parameterized tests |
| **Cross-Browser** | Multi-browser support, capabilities |
| **Parallel** | Thread-safe execution, configuration |
| **Reporting** | Extent Reports, logging, screenshots |
| **CI/CD** | GitHub Actions, Azure DevOps, Docker |

**Key Principles:**
1. Use Page Object Model for maintainability
2. Prefer explicit waits over implicit
3. Use data-testid attributes for locators
4. Keep tests independent and deterministic
5. Run tests in parallel for faster feedback
6. Integrate with CI/CD pipelines

---

*Document created for professional reference.*
* Rita Borges 🐰 *
