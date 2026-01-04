# Login Automation Framework (C# + Selenium + NUnit)

I have created a test automation framework built using C#, Selenium WebDriver, and NUnit, following the Page Object Model (POM) design pattern.  
This framework automates the login functionality of a sample web application and demonstrates best practices in test automation architecture, maintainability, and scalability.

* Features:

1. Built with C# + Selenium WebDriver + NUnit.
2. Clean Page Object Model (POM) structure.
3. JSON‑based test data management.
4. Centralized WebDriver factory.
5. Setup & teardown using NUnit lifecycle hooks.
6. Logging utility for execution traceability.
7. Positive & negative login test scenarios.
8. Easily extendable for additional test modules.
9. Ready for CI/CD integration.

* Project Structure:

LoginAutomationFramework
 ── Drivers
    WebDriverFactory.cs
 ── Pages
    LoginPage.cs 
 ── Tests
    LoginTests.cs 
 ── Utils
    ConfigReader.cs
    Logger.cs
    TestBase.cs 
 ── TestData
    credentials.json 
 ── Reports
 ── LoginAutomationFramework.csproj

* Prerequisites:

1. Windows 10/11.  
2. .NET SDK 6.0 or later.
3. Visual Studio 2022.
4. Google Chrome or any browser  

* Verify .NET installation using the below command:

dotnet --version

* Clone the repository:
   git clone https://github.com/fsydsy/LoginAutomationFramework.git

* Installing Dependencies:

All dependencies are managed via NuGet.

* Restore packages using the below command:

dotnet restore

* Running the Tests:

Using Visual Studio Test Explorer
1. Open the solution  
2. Go to Test → Test Explorer
3. Click Run All

* Test Data (in credentials.json):
  
{ "baseUrl": "https://the-internet.herokuapp.com/login", 
  "validUsername": "tomsmith", 
  "validPassword": "SuperSecretPassword!", 
  "invalidUsername": "wronguser", 
  "invalidPassword": "wrongpass" }

* Test Scenarios:

1. Positive Test
  Using Valid username + valid password  
  User should be redirected to the secure area

2. Negative Test
  Invalid username/password  
  Error message should be displayed

* This Code Follows Best Design Choices and Practices:

1. Page Object Model (POM)
Separates UI locators and actions from test logic, improving readability and maintainability.

2. WebDriver Factory
Centralized driver creation ensures:
  Cleaner test setup  
  Easy browser switching  
  Reusable configuration  

3. ConfigReader
Allows environment‑based test data without modifying code.

4. TestBase
Handles:
  WebDriver setup  
  Navigation
  Cleanup
  Logging  

5. Logging
Simple console‑based logger for debugging and execution traceability.










 

