# Build and validation record

## Provenance

- Base source and binary version: Salesforce Data Loader v67.0.0
- Modified feature: OAuth 2.0 Client Credentials Flow for command-line batch mode
- Upstream contribution: [forcedotcom/dataloader#1666](https://github.com/forcedotcom/dataloader/pull/1666)
- Production-code diff: 3 files
- Test-code diff: 2 files
- Total PR diff: 357 additions, 2 deletions
- New runtime dependencies: none

## Binary checks

- Client Credentials implementation is present in `dataloader-67.0.0.jar`.
- Patched JAR SHA-256: `5557536b3028e39cbfacb7c5f88ec21832daf46778b1b6e74cfb16a5e8c9bc20`.
- Modified classes target Java 17 bytecode.
- The patched JAR passes ZIP/JAR integrity validation.
- Class-loading smoke checks passed for `AppConfig`, `ProcessRunner`, and `OAuthClientCredentialsFlow`.
- The public distribution contains no `dataloader.key`, real `config.properties`, Consumer Secret, encrypted Consumer Secret, Consumer Key, or access token.

## Automated tests

Environment:

- Windows 11
- Eclipse Temurin JDK 17.0.19
- Apache Maven 3.9.16
- UTF-8 and English JVM locale

Results:

- `AppConfigEdgeTest`: 8/8 passed
- `OAuthClientCredentialsFlowTest`: 3/3 passed
- Full unit suite: 234 run, 1 failure, 0 errors, 1 skipped

The remaining failure is the unchanged Windows-specific `AppUtilTest.testExec`. It attempts to execute `echo` directly, but `echo` is a Windows shell built-in rather than a standalone executable. No failure occurred in code related to this change.

## Manual Salesforce E2E validation

Validated against a Salesforce organization with:

- External Client App
- OAuth 2.0 Client Credentials Flow
- Encrypted Consumer Secret
- Windows command-line batch mode using the existing `process.bat`
- Bulk API 2.0 Account query

Observed result:

- OAuth Client Credentials Flow completed successfully
- Salesforce session established successfully
- API v67.0 operation executed
- 83 Account records extracted
- 83 successes
- 0 errors
- No interactive browser login
- No username/password authentication
