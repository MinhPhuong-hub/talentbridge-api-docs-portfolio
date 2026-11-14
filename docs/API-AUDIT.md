# GitHub REST API — Pull Request Endpoint Contract Audit

**Audit date:** 2026-11-14  
**API:** GitHub REST API  
**Endpoint:** `GET /repos/{owner}/{repo}/pulls/{pull_number}`  
**API version requested and selected:** `2026-03-10`  
**Test target:** `OpenAPITools/openapi-generator`, pull request `#25673`  
**Environment:** Windows PowerShell; unauthenticated requests to a public repository  
**Result:** No discrepancies identified **within the checks performed**.

## 1. Objective and scope

Compare selected live responses from GitHub's **Get a pull request** endpoint with the published OpenAPI definition. The audit covers HTTP status codes, three response properties, the presence of all top-level required properties, selected response headers, and the observed error body.

This is a **targeted contract audit**, not exhaustive API validation or a security assessment.

## 2. Sources and test data

- [GitHub REST API — Get a pull request](https://docs.github.com/en/rest/pulls/pulls#get-a-pull-request)
- [GitHub's published OpenAPI descriptions](https://github.com/github/rest-api-description)
- OpenAPI file used: [`descriptions/api.github.com/api.github.com.2026-03-10.json`](https://github.com/github/rest-api-description/blob/main/descriptions/api.github.com/api.github.com.2026-03-10.json)
- Live resource: [OpenAPI Generator PR #25673](https://github.com/OpenAPITools/openapi-generator/pull/25673)
- Negative-test resource: pull request number `999999999` in the same repository (nonexistent at test time)

The published specification's response schema for `200` resolves to:

```json
{"$ref":"#/components/schemas/pull-request"}
```

The file was downloaded locally for inspection (14,160,984 bytes at the time of testing). The tests below were executed on 2026-11-14.

## 3. Test results

| ID | Check | Expected | Observed | Result |
| --- | --- | --- | --- | --- |
| TC-01 | Retrieve existing PR #25673 | HTTP `200` | HTTP `200`; PR number `25673`, state `open`, expected title | PASS |
| TC-02 | Validate selected property types against `pull-request` schema | `number`: integer; `state`: string; `title`: string | `Int32`, `String`, `String` in PowerShell | PASS |
| TC-03 | Validate `state` enum | `open` or `closed` | `open` | PASS |
| TC-04 | Check presence of selected required properties | `number`, `state`, `title` present | All three present | PASS |
| TC-05 | Check all top-level required properties | None absent | No missing property names printed by the check | PASS |
| TC-06 | Request nonexistent PR #999999999 | HTTP `404` | HTTP `404` | PASS |
| TC-07 | Inspect 404 response body | Readable error information | JSON contained `message`, `documentation_url`, and `status` | OBSERVED |
| TC-08 | Inspect selected HTTP response headers | JSON content type and selected API version | `application/json; charset=utf-8`; `2026-03-10` | PASS |

**Important:** The 404 body was inspected but **not validated against its complete error-response schema**. An `OBSERVED` result must not be read as full schema compliance.

## 4. Evidence

### 4.1 Successful response

Request:

```powershell
$r = Invoke-WebRequest -UseBasicParsing `
  -Uri "https://api.github.com/repos/OpenAPITools/openapi-generator/pulls/25673" `
  -Headers @{Accept="application/vnd.github+json"; "X-GitHub-Api-Version"="2026-03-10"}
$j = $r.Content | ConvertFrom-Json
[pscustomobject]@{StatusCode=$r.StatusCode; Number=$j.number; State=$j.state; Title=$j.title}
```

Observed output:

```text
StatusCode Number State Title
---------- ------ ----- -----
       200  25673 open  docs: correct npx package resolution guidance
```

The observed PowerShell types were `Int32` for `number` and `String` for `state` and `title`. The value of `state` was `open`, which is allowed by the published schema enum (`open`, `closed`).

### 4.2 OpenAPI schema inspection

The schema was read from the downloaded OpenAPI JSON in PowerShell:

```powershell
$spec = Get-Content "$HOME\github-openapi-2026-03-10.json" -Raw | ConvertFrom-Json
$pullSchema = $spec.components.schemas.'pull-request'
$pullSchema.properties | Select-Object number, state, title | ConvertTo-Json -Depth 5
```

Relevant contract declarations:

| Property | Contract definition | Observed value/type |
| --- | --- | --- |
| `number` | `type: integer`; required | `25673` / `Int32` |
| `state` | `type: string`; enum `open`, `closed`; required | `open` / `String` |
| `title` | `type: string`; required | `docs: correct npx package resolution guidance` / `String` |

All top-level required property names were checked with:

```powershell
$pullSchema.required | Where-Object {
    $j.PSObject.Properties.Name -notcontains $_
}
```

**Observed:** no output (no missing top-level required property names). This checks property **presence**, not the types, nullability, or constraints of every required property.

### 4.3 Nonexistent pull request

The endpoint was called with PR number `999999999`. It returned HTTP `404` and the following observed JSON body:

```json
{
  "message": "Not Found",
  "documentation_url": "https://docs.github.com/rest/pulls/pulls#get-a-pull-request",
  "status": "404"
}
```

The JSON property `status` is a **string** in the observed body. No contract defect is asserted: its declared type in the error-response schema was not checked in this audit.

### 4.4 Selected response headers

Headers observed on the successful request:

| Header | Observed value |
| --- | --- |
| `Content-Type` | `application/json; charset=utf-8` |
| `x-github-api-version-selected` | `2026-03-10` |
| `X-RateLimit-Limit` | `60` |
| `X-RateLimit-Remaining` | `59` |
| `X-RateLimit-Used` | `1` |
| `X-RateLimit-Resource` | `core` |
| `Date` | `Sat, 14 Nov 2026 12:59:08 GMT` |

A GitHub request ID and `ETag` were also returned. Rate-limit values describe that response at that point in time; they are **not** general promises about every caller's quota.

## 5. Findings and limitations

**Finding:** No deviations were identified in the selected tests against the downloaded `2026-03-10` specification.

**Not tested:**

- Full recursive schema validation of the 200 response (nested objects, arrays, formats, and additional constraints)
- Full schema validation of the 404 error body
- Authentication and authorization behavior, private repositories, or permission boundaries
- Other status codes, rate-limit exhaustion, conditional requests, or write operations
- Variability across other pull requests, repositories, or API versions

The observed response and PR state are time-dependent. Re-running these tests later may yield different values without implying an API regression.

## 6. Follow-up

If this audit is expanded, the highest-value next step is to validate the complete `200` response using an OpenAPI-compatible validator against the published `pull-request` schema. Record the validator, version, command, and unmodified results. Do not report additional PASS outcomes until those tests have actually run.
