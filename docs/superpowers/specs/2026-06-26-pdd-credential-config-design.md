# PDD Automation Credential Config Design

## 1. Scope

This document only covers the first sub-module of the project: local credential configuration.

In-scope:
- Configure login credentials for the source purchasing site
- Configure login credentials for the PDD merchant backend
- Define local file structure, validation rules, and logging rules
- Define what counts as verified vs unverified for this module

Out-of-scope:
- Product selection logic
- Source site scraping logic
- PDD listing form automation
- Final product submission/publish
- Douyin implementation details

## 2. Confirmed Project Facts

Confirmed on 2026-06-26:
- Source purchasing site login page: `http://fs.bzffs.cc/index.php`
- PDD merchant backend login page: `https://mms.pinduoduo.com/login`
- Initial project goal is PDD-first
- Douyin will be reserved as a later extension
- Listing publish/submit must remain manual for phase one
- Every automation function must be based on real page inspection and extracted front-end structure
- No feature may be claimed as verified unless it has been actually executed and confirmed

## 3. Design Goals

The credential module must satisfy these goals:

1. Allow the operator to fill in account/password manually in a local file
2. Keep real credentials out of version-controlled template files
3. Fail fast when required config is missing or incomplete
4. Prevent password leakage in logs
5. Provide a stable config contract for later automation modules

## 4. Recommended Approach

Recommended approach:
- Use `config.json` for local real credentials
- Use `config.example.json` as the committed template

Reason:
- It is the simplest practical solution for the current phase
- It avoids blocking progress with early encryption work
- It keeps later sessions aligned on the required field structure

Rejected for now:
- Plain `config.json` only, without template: too fragile for handoff
- Encrypted local credential storage: too heavy for the first module

## 5. File Layout

Planned files at project root:

- `config.example.json`
- `config.json`

Rules:
- `config.example.json` contains field definitions and placeholder values only
- `config.json` contains real local credentials filled by the operator
- `config.json` must not be committed to any repository
- If git is later initialized, `.gitignore` must include `config.json`

## 6. Config Schema

Proposed structure:

```json
{
  "sourceSite": {
    "baseUrl": "http://fs.bzffs.cc/index.php",
    "username": "",
    "password": ""
  },
  "pdd": {
    "baseUrl": "https://mms.pinduoduo.com/login",
    "username": "",
    "password": ""
  }
}
```

Field rules:
- `sourceSite.baseUrl`: fixed source purchasing site login URL
- `sourceSite.username`: required, non-empty string
- `sourceSite.password`: required, non-empty string
- `pdd.baseUrl`: fixed PDD merchant login URL
- `pdd.username`: required, non-empty string
- `pdd.password`: required, non-empty string

Current design decision:
- `baseUrl` is kept in config for visibility and future extensibility
- Phase one does not support multiple accounts per platform

## 7. Runtime Rules

When the program starts:

1. Read `config.json`
2. Parse JSON strictly
3. Validate presence of `sourceSite` and `pdd`
4. Validate `username` and `password` fields are present and non-empty
5. Abort execution if validation fails

Failure behavior:
- Missing file: show explicit error telling the operator to copy from `config.example.json`
- Invalid JSON: show explicit parse error
- Missing field: show explicit field path in the error
- Empty username/password: show explicit validation error and stop login automation

The credential module must not:
- Guess defaults for missing credentials
- Continue with partial credentials
- Prompt interactive fallback input in phase one

## 8. Logging Rules

Logging is mandatory, but password leakage is forbidden.

Allowed log content:
- Config file load started
- Config file load succeeded/failed
- Which platform config was checked
- Whether username exists
- Whether password exists
- Whether schema validation passed

Forbidden log content:
- Raw password
- Password length
- Full config dump
- Screenshot or page capture containing credentials after fill

Recommended log style:
- `config.load.start`
- `config.load.success`
- `config.load.failure`
- `config.validate.start`
- `config.validate.success`
- `config.validate.failure`

## 9. Verification Standard

This module can only be called "verified" if all of the following have actually happened:

1. `config.json` was read successfully in a real run
2. Missing-file handling was exercised and confirmed
3. Missing-field or empty-field handling was exercised and confirmed
4. Logs were inspected and confirmed to contain no plaintext password

This module must remain "unverified" if:
- Only the file format exists
- Validation has not been executed
- Error branches have not been exercised
- Logging behavior has not been inspected

Required wording discipline:
- Use "designed" or "implemented but unverified" until real execution completes
- Use "verified" only after successful execution evidence exists

## 10. Dependency on Future Modules

This credential module is a prerequisite for:
- Auto-login to source purchasing site
- Auto-login to PDD merchant backend
- Later page inspection automation
- Later field autofill automation

Future modules must consume credentials from this config layer instead of embedding them in scripts.

## 11. Documentation Process Rule

For this project, every completed functional step must produce a progress record that includes:
- Goal of the step
- Real page inspected
- Key front-end structures extracted
- What was automated
- What was actually verified
- What remains unverified
- Risks/blockers for the next session

This rule is mandatory because the project must not rely on guessed selectors or guessed page behavior.

## 12. Reserved Extension for Douyin

Douyin is not part of the current implementation scope, but the config design leaves room for extension by adding another top-level block later, for example:

```json
{
  "douyin": {
    "baseUrl": "",
    "username": "",
    "password": ""
  }
}
```

No Douyin runtime behavior is defined in this document.

## 13. Open Items

Not yet designed in this document:
- Exact programming language/runtime
- Exact location/format of runtime logs
- Whether config schema validation will be handwritten or library-based
- Whether future config values will include cookies, 2FA helpers, or browser profiles

These items should be decided in later design steps, not assumed here.

## 14. Status

Current status of this document:
- Design complete for the credential configuration module
- Not implemented
- Not runtime-verified
- Not committed because the current folder is not a git repository

