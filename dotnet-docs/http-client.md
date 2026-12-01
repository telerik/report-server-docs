---
title: Report Server for .NET HTTP Client
page_title: Using the Report Server for .NET HTTP Client
description: "Review the authentication, resource, report revision, and document rendering methods in Telerik.ReportServer.Net.HttpClient."
slug: rs-net-http-client
tags: report,server,dotnet,rest,api,nuget
published: true
position: 5
---

# Report Server for .NET HTTP Client

`Telerik.ReportServer.Net.HttpClient` provides .NET methods for calling the Report Server REST API. It handles authentication, HTTP requests, and conversion between API responses and .NET models.

This article explains common method groups, their inputs, and their results.

>caution It is strongly recommend backing up the configured Report Server storage before using the API, as it helps get back to a previous state in case of an unexpected change. For backup details, see [manual backup guidance]({%slug storage-backup%}#manual-backup).

## Package

The package is available from [NuGet.org](https://www.nuget.org/packages/Telerik.ReportServer.Net.HttpClient). It targets .NET 8 (`net8.0`) and compatible later versions. It does not support .NET Framework. Use a package version that matches the Report Server release.

## Client and Authentication

`Settings.BaseAddress` identifies the Report Server root URL. The client builds API routes from this address, so it must not include `/api/reportserver/v3` or a page path.

The following fragment illustrates client initialization and token authentication:

{{source=CodeSnippets\ReportServerNet\HttpClientGuide.cs region=ClientAndAuthentication}}

`LoginWithToken(string personalAccessToken)` exchanges a personal access token for a session bearer token. The personal access token must be active and have the **Report Server** API scope. For token details, see [Token Authentication]({%slug rs-net-token-authentication%}). `Login(string username, string password)` (the alternative login method) authenticates a local account. `Logout()` ends the current session and clears the client's authorization header. Both login methods apply the signed-in account's permissions to later requests.

## Reading Categories and Reports

Read methods return resources visible to the authenticated account. A successful response does not imply access to every category or report on the server.

| Method | Result |
| --- | --- |
| `GetCategories()` | Returns the categories visible to the account. |
| `GetCategories(ReportAccessMode)` | Returns categories for which the account has the requested access mode. |
| `GetCategory(string categoryId)` | Returns one category by ID. |
| `GetCategoryReports(string categoryId)` | Returns report information for one category. |
| `GetReportInfo(string reportId)` | Returns information for one report. |
| `GetReportInfos()` | Returns a collection of report information. |
| `GetReportInfosInCategory(string categoryId)` | Returns report information for one category. |

`Category.Id` and `ReportInfo.Id` are server-assigned identifiers. The methods that accept IDs use them to identify a resource.

## Managing Categories

Category methods create, retrieve, update, and delete category resources. `CreateCategory` and `UpdateCategory` return a `Category` object. The returned `Id` identifies the resource for later requests.

| Method | Input | Result |
| --- | --- | --- |
| `GetCategory(string categoryId)` | Category ID | The matching `Category`. |
| `CreateCategory(CreateCategoryData)` | Category data, including its name | The created `Category`, including its ID. |
| `UpdateCategory(Category)` | Category with its ID and updated values | The updated `Category`. |
| `DeleteCategory(string categoryId)` | Category ID | No return value. |

The following fragment shows the data type used to create a category:

{{source=CodeSnippets\ReportServerNet\HttpClientGuide.cs region=CreateCategory}}

## Managing Reports and Revisions

`CreateReport` uploads a report definition and returns `ReportInfo`. The request includes the target category ID, report name, file extension, and definition bytes. `UpdateReport` changes report metadata; it does not upload report content. Use revision methods to add or retrieve report definitions.

The following fragment shows the main inputs for a report upload:

{{source=CodeSnippets\ReportServerNet\HttpClientGuide.cs region=CreateReport}}

| Method | Behavior |
| --- | --- |
| `GetReportRevisions(string reportId)` | Returns revision metadata for a report. |
| `GetReportRevision(string reportId, int revisionId)` | Returns the specified revision and its definition content. |
| `GetLatestReportRevision(string reportId)` | Returns the latest revision and its definition content. |
| `AddReportRevision(string reportId, CreateReportRevisionData)` | Adds a revision to an existing report. The request includes the file extension, definition bytes, and an optional comment. |
| `DeleteReportRevision(string reportId, string revisionId)` | Deletes the specified revision. |
| `DeleteReport(string reportId, string revisionId = null)` | Deletes one revision when a revision ID is supplied; otherwise, deletes the report. |

Adding a revision preserves the report resource and its ID. Deleting a report can also modify or delete scheduled tasks and data alerts associated with that report.

## Generating Documents

`CreateDocument(CreateDocumentData)` requests a rendered document and returns a document ID. The request identifies the report, output format, and any parameter values. The document ID is separate from the report ID.

The following fragment illustrates a PDF request with report parameters:

{{source=CodeSnippets\ReportServerNet\HttpClientGuide.cs region=CreateDocument}}

`GetDocument(string documentId)` returns the rendered document as a byte array. The first download request may return `202 Accepted` while the document is processing. The client then polls the status endpoint with a 100-millisecond delay between attempts, for up to 100 attempts. When the status reports ready, the client retries the download and returns the bytes. The call is synchronous and does not return intermediate status updates. If the document remains unavailable, the client throws `ReportServerClientException`.

`GetDocumentStatus(string documentId)` makes one status request and returns the current readiness, page count, and document URL. It does not wait for readiness or download the document. Applications that need progress information can call it at their chosen interval.

## Permissions

The server evaluates each method under the authenticated account. Read operations require access to the requested resources. Create, modify, and delete operations require the corresponding permissions. User and role management methods require administrative access. For permission details, see [User Roles]({%slug user-roles%}).

## SDK Example Projects

The SDK example projects provide complete runnable walkthroughs. Use their included README files for configuration and execution instructions.

- **Windows:** The installer selects the example by default and installs it under `Tools/ReportServerHttpClient.Demo` in the [Report Server installation folder]({%slug dotnet-installation-on-windows%}). Deselect it during the installer's **Customize** step to omit it. The installed folder includes the solution, WinForms and console projects, report assets, and a README.
- **Linux:** The [non-Windows installer archive]({%slug dotnet-installation-on-linux%}) includes `ReportServerHttpClient.Demo` next to the installer executable. The folder contains the console project and its README.
- **Standalone archive:** `Telerik_ReportServer_Net_SdkExamples_<version>.zip` is available under **Other Setup Files** on your Telerik account Downloads page. It includes the solution, WinForms and console projects, report assets, and a README.

## See Also

- [REST API V3 Reference](/dotnet-docs/rest-api/v3/api-reference)
- [Token Authentication]({%slug rs-net-token-authentication%})
- [User Roles]({%slug user-roles%})
- [Manual backup guidance]({%slug storage-backup%}#manual-backup)