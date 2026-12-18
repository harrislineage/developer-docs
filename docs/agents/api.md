---
title: "WikiTree API"
description: "API usage requirements, request construction, application identification, resource management, and response handling."
audience: "AI coding agents"
---

> **Documentation Index**
>
> Retrieve the [documentation index](README.md) to identify additional documentation relevant to the current task.

# WikiTree API

## API Reference

Retrieve the relevant action documentation from the [WikiTree API repository](https://github.com/wikitree/wikitree-api) before implementing API requests.

Use the documented parameters, supported fields, request formats, and response structures for each action. Do not infer an action's behavior from another action.

The API provides read-only access to WikiTree information. It does not provide general-purpose profile creation, modification, or deletion operations.

For actions that return profile data, consult the [getProfile field reference](https://github.com/wikitree/wikitree-api/blob/main/getProfile.md#results) in conjunction with the selected action's documentation for supported fields, data types, and field meanings.

## Endpoint

- URL: `https://api.wikitree.com/api.php`
- Methods: GET, POST
- GET parameters: URL query string
- POST parameters: `application/x-www-form-urlencoded`
- Response format: JSON

### Browser-Based API Access

Browser-based API requests are subject to Cross-Origin Resource Sharing (CORS) restrictions.

The WikiTree Apps Server (`apps.wikitree.com`) provides a supported hosting environment for browser-based applications.

When delivering a browser-based application that uses the WikiTree API, MUST inform the user of these restrictions and provide instructions for hosting and testing the application in a supported environment.

Direct users who need hosting to the [WikiTree Apps Server documentation](https://www.wikitree.com/wiki/Help:WikiTree_Apps_Server) for instructions on requesting an account and hosting their applications.

Do not instruct users to disable browser security protections to bypass CORS restrictions.

## Application Identification

Include a consistent, descriptive `appId` parameter with API requests.

Application identifiers may contain letters, numbers, underscores, and hyphens.

Requests without an application identifier are subject to restrictive rate limits or, for actions that require an identifier (such as `getConnections`), are rejected.

### Application Requests

Use an identifier that identifies the application.

```text
appId=ExampleAncestorChart
```

When modifying an existing application, reuse its established application identifier and API request mechanism.

### Direct AI Agent Requests

When making API requests directly, outside the execution of an application, use an identifier beginning with `AI-` that identifies the AI agent or service.

Examples:

```text
appId=AI-Claude
appId=AI-ChatGPT
appId=AI-Gemini
```

This includes exploratory requests, development tests, and direct information retrieval.

Do not rotate, fabricate, or impersonate application identifiers to circumvent access restrictions.

## Available Actions

Select the appropriate action and retrieve its linked documentation before implementing the request.

| Action | Purpose |
| --- | --- |
| [`getPerson`](https://github.com/wikitree/wikitree-api/blob/main/getPerson.md) | Retrieve a profile by WikiTree ID or User ID. |
| [`getProfile`](https://github.com/wikitree/wikitree-api/blob/main/getProfile.md) | Retrieve a profile by WikiTree ID or Page ID. |
| [`getPeople`](https://github.com/wikitree/wikitree-api/blob/main/getPeople.md) | Retrieve multiple profiles by WikiTree ID or User ID, with optional retrieval of related profiles. |
| [`getRelatives`](https://github.com/wikitree/wikitree-api/blob/main/getRelatives.md) | Retrieve parents, children, siblings, and/or spouses for one or more profiles identified by WikiTree ID or User ID. |
| [`getConnections`](https://github.com/wikitree/wikitree-api/blob/main/getConnections.md) | Retrieve the relationship path and/or degrees of separation between two profiles identified by WikiTree IDs or User IDs. |
| [`getBio`](https://github.com/wikitree/wikitree-api/blob/main/getBio.md) | Retrieve profile biography content by WikiTree ID or User ID. |
| [`getPhotos`](https://github.com/wikitree/wikitree-api/blob/main/getPhotos.md) | Retrieve photographs associated with a profile identified by WikiTree ID or Page ID. |
| [`getWatchlist`](https://github.com/wikitree/wikitree-api/blob/main/getWatchlist.md) | Retrieve profiles on the authenticated member's Watchlist. |
| [`getCategories`](https://github.com/wikitree/wikitree-api/blob/main/getCategories.md) | Retrieve categories associated with a profile identified by WikiTree ID or Page ID. |
| [`searchPerson`](https://github.com/wikitree/wikitree-api/blob/main/searchPerson.md) | Search for person profiles using genealogical criteria. |
| [`getDNATestsByTestTaker`](https://github.com/wikitree/wikitree-api/blob/main/getDNATestsByTestTaker.md) | Retrieve DNA tests and associated test information for a test taker identified by WikiTree ID or User ID. |
| [`getConnectedProfilesByDNATest`](https://github.com/wikitree/wikitree-api/blob/main/getConnectedProfilesByDNATest.md) | Retrieve profiles connected to a test taker identified by WikiTree ID or User ID through a specified DNA test ID. |
| [`getConnectedDNATestsByProfile`](https://github.com/wikitree/wikitree-api/blob/main/getConnectedDNATestsByProfile.md) | Retrieve DNA tests and associated test-taker profiles connected to a profile identified by WikiTree ID or User ID. |
| [`clientLogin`](https://github.com/wikitree/wikitree-api/blob/main/authentication.md) | Manage API authentication, including member login, authentication confirmation, login status verification, and logout. |

Use `getPeople` as the preferred action for retrieving person profiles and related genealogical data. It is the most comprehensive profile retrieval action, supporting multiple starting profiles and ancestor, descendant, and nuclear family traversal within a single request.

Use other actions when their specific functionality or response structure better suits the application's requirements.

## Profile Identifiers

WikiTree uses multiple identifiers that are not interchangeable.

| Identifier | Example | Description |
| --- | --- | --- |
| WikiTree ID | `Windsor-1` | Named identifier used in profile URLs and supported API parameters. |
| User ID | `64662` | Numeric person identifier used in profile URLs, supported API parameters, and relationship fields. |
| Page ID | `74517` | Numeric page identifier used in supported API parameters. |

The numeric suffix of a WikiTree ID is not the person's User ID or Page ID.

### Profile URLs

Person profile URLs support both WikiTree IDs and User IDs.

- `https://www.wikitree.com/wiki/Windsor-1`
- `https://www.wikitree.com/wiki/64662`

A URL containing a User ID redirects to the corresponding WikiTree ID URL.

Page IDs are not supported as identifiers in profile URLs. A numeric Page ID may resolve to an unrelated person profile if its value matches that profile's User ID.

### API Requests

Use the identifier type documented for the selected action. Using an incorrect numeric identifier type may return an unrelated profile without generating an error.

### Renamed and Merged Profiles

WikiTree IDs may change when profiles are renamed or merged. Do not assume that all API actions automatically resolve redirects. Consult the selected action's documentation for redirect handling.

## Request Construction

### Field Selection

Request only the fields required by the application.

Where supported, specify fields using a comma-separated `fields` parameter.

Example:

```text
fields=Id,Name,FirstName,LastNameAtBirth,BirthDate,DeathDate,Father,Mother
```

Do not request all available fields unless the functionality requires them.

Default fields vary by action. Do not assume that omitting `fields` returns a complete profile.

### Multiple Profile Retrieval

Use `getPeople` when retrieving information about multiple known profiles.

Supply profile identifiers through the documented `keys` parameter.

Example:

```text
action=getPeople
keys=Windsor-1,Bowes-Lyon-5,Sachsen-Coburg_und_Gotha-4
fields=Id,Name,FirstName,LastNameAtBirth,BirthDate,DeathDate
appId=ExampleProfileLookup
```

Deduplicate identifiers before constructing requests.

Do not issue separate requests for individual profiles when a supported batch operation can retrieve the required information.

### Relationship Retrieval

Use documented relationship retrieval capabilities rather than recursively requesting individual profiles when an existing action can retrieve the required relationships.

Use the `ancestors`, `descendants`, and `nuclear` parameters of `getPeople` where appropriate.

### Request Limits

Consult the selected action's documentation for applicable limits, including:

- Number of starting profiles.
- Relationship traversal depth.
- Number of returned results.
- Pagination parameters.

Maximum supported values are technical limits, not recommended values for every request.

### Pagination

Use action-specific pagination parameters.

Do not assume that all actions support pagination or that their pagination parameters behave identically.

For `getPeople`, pagination applies to related profiles returned through relationship traversal. The initially requested profiles are not subject to the same pagination behavior.

When implementing pagination:

- Use the documented starting position and result limit.
- Account for initially requested profiles appearing separately from paginated related profiles.
- Deduplicate returned profiles where necessary.
- Stop when the requested result set has been retrieved.

Do not infer completion solely from the total number of profiles in a response without accounting for the action's pagination behavior.

## Resource Usage

WikiTree API requests consume shared infrastructure resources.

- Reuse information already retrieved during the operation.
- Defer retrieval of optional information until required.
- Stop retrieving information when the requested operation is complete.

For example, an ancestor chart should not retrieve complete biographies for every ancestor when the chart only displays names and dates.

An application that displays detailed profile information when a user selects a person can retrieve that additional information at the time of selection.

### Rate Limits

Respect applicable API rate limits.

Treat rate limits as maximum permitted request rates, not recommended operating rates.

Account for requests generated by:

- Initial application loading.
- User interactions.
- Background processing.
- Pagination.
- Concurrent operations.
- Automatic retries.

Avoid unnecessary parallel requests and uncontrolled request bursts.

Do not distribute requests across multiple application identifiers, accounts, or network paths to circumvent restrictions.

When a rate limit is encountered, stop or defer further requests as appropriate to the documented restriction.

## Privacy and Authentication

The information returned by the API depends on profile privacy settings and the requesting member's authorized access.

Unauthenticated requests may return restricted, incomplete, or placeholder profile information.

Authenticated requests may provide additional information available to the authenticated member.

Do not interpret restricted information as nonexistent information.

### Missing and Placeholder Values

Account for the documented meanings of:

- Omitted fields.
- Empty strings.
- `null` values.
- Zero-valued relationship identifiers.
- Negative privacy-related placeholder values.

These values do not necessarily have the same meaning across all fields or actions.

Consult the field and action documentation before interpreting these values.

### Authentication

When authenticated API access is required, follow the [Authentication Instructions](authentication.md).

## Response Handling

The API returns action-specific JSON structures.

An HTTP 200 response does not necessarily indicate a successful API operation.

Validate the response against the documented structure and status conventions of the selected action.

API status values may be numeric, strings, or absent, depending on the action. Do not assume a universal response or error structure across API actions.

Preserve underlying error information for troubleshooting. Do not report all request failures as network connectivity issues.

Retry only failures that are reasonably expected to be temporary. Respect the `Retry-After` response header when provided. Do not repeatedly retry known CORS, authentication, or access restriction failures.

## Data Interpretation

### Dates

WikiTree dates may contain incomplete precision.

| Value | Interpretation |
| --- | --- |
| `1850-00-00` | Known year; unknown month and day |
| `1850-06-00` | Known year and month; unknown day |
| `1850-06-15` | Complete date |

Preserve recorded date precision. Do not substitute unknown date components with arbitrary values.

Account for documented date certainty and status fields where relevant.

### Names

Select name fields according to the application's purpose.

Do not assume that the last name at birth is the person's current surname or that the first name at birth is their preferred first name.

Preserve recorded spelling, capitalization, punctuation, and diacritics.

### Locations

Location fields may contain historical place names and jurisdictions.

Preserve recorded location values unless the application specifically requires normalization or transformation.

### Relationships

Distinguish between recorded parental relationships and biological parental relationships where relevant.

Do not interpret missing or privacy-restricted relationship information as confirmation that a relationship does not exist.

Do not interpret an omitted relationship field as confirmation that the relationship is not recorded. Distinguish between unknown, restricted, and unavailable relationship information where the API response permits.

### Retry Behavior

Use bounded retries and increasing delays for temporary failures where appropriate.

Do not automatically retry failures caused by:

- Invalid parameters.
- Unsupported actions.
- Invalid profile identifiers.
- Privacy restrictions.
- Authentication failures requiring member interaction.
- Access restrictions that require intervention.

Respect server-provided retry instructions where available.

## Caching

Account for changes to profile information, relationships, identifiers, and privacy settings when reusing cached API responses.

Do not share cached authenticated information across users unless the information is independently available to those users.

Avoid introducing persistent caching of restricted information unless the application can preserve its applicable access restrictions.