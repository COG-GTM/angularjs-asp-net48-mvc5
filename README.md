# Angular with .NET Framework
A demo project that serves an Angular 21 app from an ASP.NET MVC 5 site on .NET Framework 4.8. It started as an
AngularJS + jQuery app; that code has been replaced by an Angular CLI build.

## Features

- Angular 21 - installed using npm and built with the Angular CLI into `Content/app/browser/`
- .NET Framework 4.8
- ASP.NET MVC 5 host page (`Views/Landing/Index.cshtml`) that loads the Angular build output

## Prerequisites

- Windows 10/11 - Older versions of Windows may work but have not been tested.
- [Visual Studio 2022](https://visualstudio.microsoft.com/downloads/) - The free *Community Edition* is sufficient.
Install the *ASP.NET and web development* workload, which provides the web application build targets and IIS Express.
Older versions of Visual Studio may work but have not been tested.
- [.Net Framework 4.8](https://dotnet.microsoft.com/en-us/download/dotnet-framework) - This can optionally be installed
as part of the Visual Studio 2022 installation as well.
- [Node.js](https://nodejs.org/) 20.x (20.19 or later), 22.x (22.12 or later), or 24+ (required by Angular 21) and
  npm. Node 18 (the version in `.nvmrc`) and Node 22.0-22.11 fail at `npm run build`; odd-numbered releases such as
  Node 23 are unsupported (the CLI only warns).

## Getting Started
- Clone repository: `git clone https://github.com/COG-GTM/angularjs-asp-net48-mvc5.git`.
- Switch to the project's directory: `cd angularjs-asp-net48-mvc5`.
- Install npm packages: `npm install`. No XLTS.dev registry token is needed. This also runs `npx playwright install`,
  which downloads the Playwright browsers.
- Build the Angular app into `Content/app/browser/`: `npm run build`. Visual Studio does not run this step, and the
  page stays blank without it. Rerun it (or use `npm run watch`) after changing files in `src/`.
- Open the project in Visual Studio. NuGet packages are restored from `packages.config` on the first build.
- Run the project by pressing the `F5` key or using the green start button in the toolbar. IIS Express serves the site
  at `http://localhost:51267/` and opens it in your web browser.
