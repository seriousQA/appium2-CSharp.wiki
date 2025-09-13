1) Build the project.
2) Generate .trx report using Microsoft.Testing.Extensions.TrxReport:

(!) Make sure the path and framework version (net8.0) match your build output. 
Run this command from the root of your workspace.
```terminal
// to run only the Settings test from MSTestProject.dll with the trx-logger:
dotnet test MSTestProject/bin/Debug/net8.0/MSTestProject.dll --filter "Name=Settings" --logger:trx
```
trx-file is created at "your\path\to\appium2-CSharp\TestResults\"

(!) There is no NuGet package to add for MSTest Allure integration. The only way is to use the allure-commandline to generate report from trx-file.

3) To generate an Allure report from the .trx file (the test result format from MSTest), follow these steps:

A1) Install allure-commandline:
```terminal
npm install -g allure-commandline
```
A2) Then generate the report:
```terminal
// allure generate <allure-results_folder>
allure generate "your\path\to\appium2-CSharp\TestResults\"
```
A3) Open the report:
```terminal
// allure open <output_folder>
allure open "your\path\to\appium2-CSharp\TestResults\allure-report\"
```

<img width="1100" height="500" alt="image" src="https://github.com/user-attachments/assets/c0e7203e-e9a9-4bd7-9645-e7f6d196d55b" />

A4) Press <Ctrl+C> to exit

