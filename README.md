# Salesforce Data Loader — OAuth Client Credentials build

> [!IMPORTANT]
> This is an **unofficial modified build** of Salesforce Data Loader. It is not an official Salesforce release and is not supported by Salesforce.

- Base version: Salesforce Data Loader v67.0.0
- Upstream: [forcedotcom/dataloader](https://github.com/forcedotcom/dataloader)
- Upstream contribution: [PR #1666](https://github.com/forcedotcom/dataloader/pull/1666)
- Japanese guide: [README_JA.md](README_JA.md)

## Download and install

1. Download the ZIP and its `.sha256` file from the [latest GitHub Release](https://github.com/ponpoke/dataloader-client-credentials-release/releases/latest).
2. Verify the downloaded ZIP:

   ```powershell
   Get-FileHash .\dataloader-client-credentials-v67.0.0.zip -Algorithm SHA256
   ```

3. Confirm that the output matches the value in `dataloader-client-credentials-v67.0.0.zip.sha256`.
4. Extract the ZIP.
5. Run `install.bat` from the extracted directory.
6. Complete the normal Data Loader installation.
7. Locate the installed Data Loader `bin` directory containing `encrypt.bat` and `process.bat`.

Requirements:

- Java 17 or later
- A Salesforce External Client App with OAuth Client Credentials Flow enabled
- A dedicated Run As / integration user with the permissions required by the batch job

The package retains the upstream `install.command`, but this modified authentication flow has been manually validated only with Windows command-line batch mode.

## Summary

Adds OAuth 2.0 Client Credentials Flow support for Data Loader command-line batch mode using External Client App credentials.

Addresses [forcedotcom/dataloader#1658](https://github.com/forcedotcom/dataloader/issues/1658).

## Motivation

Data Loader command-line batch mode currently supports username/password authentication or interactive OAuth authentication.

For unattended service-to-service batch jobs, interactive browser authentication is not suitable. This change adds an opt-in OAuth 2.0 Client Credentials Flow while preserving the existing authentication behavior by default.

## Configuration

Enable the flow with:

```properties
sfdc.oauth.flow=client_credentials

sfdc.oauth.Production.eca.clientid=<client-id>
sfdc.oauth.Production.eca.clientsecret=<encrypted-client-secret>

process.encryptionKeyFile=<key-file>
```

This reuses the existing External Client App configuration and Data Loader encryption mechanisms.

When `sfdc.oauth.flow` is not specified, the existing authentication behavior remains unchanged.

Unsupported non-empty OAuth flow values are rejected with a configuration error.

## Setup and usage

### 1. Create an External Client App

In Salesforce Setup:

1. Go to **External Client App Manager**.
2. Click **New External Client App**.
3. Configure the basic application information.
4. Enable OAuth.
5. Add the `api` OAuth scope.
6. Enable **Client Credentials Flow**.

For example:

- **OAuth Scope**: `Manage user data via APIs (api)`
- **Enable Client Credentials Flow**: Enabled

A callback URL may be required when configuring OAuth, although it is not used by the Client Credentials Flow itself.

### 2. Configure the Client Credentials policy

Open the External Client App and configure its policy:

- **Enable Client Credentials Flow**: Enabled
- **Run As**: Select the Salesforce user that Data Loader should run as
- **IP Relaxation**: Configure according to the organization's security policy

Data Loader operations run with the permissions of the configured **Run As** user.

That user must therefore have the required object, field, and operation permissions for the Data Loader process.

### 3. Get the client credentials

From the External Client App settings, obtain:

- Consumer Key
- Consumer Secret

The Consumer Key is used as the client ID.

The Consumer Secret should be encrypted using Data Loader's existing `encrypt.bat` utility before storing it in `config.properties`.

### 4. Create an encryption key

From the Data Loader `bin` directory:

```powershell
.\encrypt.bat -k "C:\Users\username\dataloaderconfig\dataloader.key"
```

This creates the encryption key used to protect the Consumer Secret.

The key file should be stored securely and must not be committed to source control.

### 5. Encrypt the Consumer Secret

Encrypt the Consumer Secret:

```powershell
.\encrypt.bat -e "YOUR_CONSUMER_SECRET" "C:\Users\username\dataloaderconfig\dataloader.key"
```

Copy the encrypted output into `config.properties`.

Only the Consumer Secret is encrypted. The Consumer Key is stored as-is.

### 6. Configure `config.properties`

Production example:

```properties
sfdc.oauth.flow=client_credentials
sfdc.oauth.environment=Production

sfdc.oauth.Production.eca.clientid=YOUR_CONSUMER_KEY
sfdc.oauth.Production.eca.clientsecret=YOUR_ENCRYPTED_CONSUMER_SECRET

process.encryptionKeyFile=C:/Users/username/dataloaderconfig/dataloader.key
sfdc.endpoint=https://login.salesforce.com
```

A copyable file is available at [examples/config.properties.production.example](examples/config.properties.production.example).

Using `/` in Windows paths is recommended in Java `.properties` files.

Alternatively, backslashes must be escaped:

```properties
process.encryptionKeyFile=C:\\Users\\username\\dataloaderconfig\\dataloader.key
```

For Client Credentials Flow, `sfdc.username` and `sfdc.password` are not required.

For a Sandbox, use the Sandbox-specific settings:

```properties
sfdc.oauth.flow=client_credentials
sfdc.oauth.environment=Sandbox

sfdc.oauth.Sandbox.eca.clientid=YOUR_CONSUMER_KEY
sfdc.oauth.Sandbox.eca.clientsecret=YOUR_ENCRYPTED_CONSUMER_SECRET

process.encryptionKeyFile=C:/Users/username/dataloaderconfig/dataloader.key
sfdc.endpoint=https://test.salesforce.com
```

A copyable file is available at [examples/config.properties.sandbox.example](examples/config.properties.sandbox.example).

Authentication settings can remain in the shared `config.properties`. An Account extract example is provided in [examples/process-conf.xml.example](examples/process-conf.xml.example). Adjust its output path, SOQL, object, and operation for your environment.

If a property exists in both `process-conf.xml` and `config.properties`, the process-level value takes precedence. Remove old `sfdc.username` and `sfdc.password` overrides from the selected process when using Client Credentials Flow.

### 7. Run the existing batch process

Existing Data Loader command-line invocation remains unchanged:

```powershell
.\process.bat "C:\Users\username\dataloaderconfig" accountInsert
```

For example, an extract process can be run with:

```powershell
.\process.bat "C:\Users\username\dataloaderconfig" csvAccountExtractProcess
```

The second argument must match a bean ID in `process-conf.xml`. The included [example process configuration](examples/process-conf.xml.example) uses `accountExtractProcess`:

```powershell
.\process.bat "C:\Users\username\dataloaderconfig" accountExtractProcess
```

On successful authentication, the log contains:

```text
OAuth Client Credentials Flow completed successfully using External Client App
```

followed by the normal Salesforce session establishment.

No interactive browser login or username/password authentication is required.

## Implementation

- Adds `sfdc.oauth.flow=client_credentials` as a read-only configuration option.
- Reuses the existing External Client App client ID and encrypted client secret configuration.
- Exchanges the configured client credentials at the Salesforce OAuth token endpoint.
- Passes the returned access token and instance URL into the existing Data Loader session flow.
- Skips username/password requirements only when Client Credentials Flow is explicitly selected.
- Rejects unsupported explicit OAuth flow values.
- Preserves the existing authentication behavior when `sfdc.oauth.flow` is not configured.
- Adds tests for successful token exchange, missing client secret, rejected token requests, and read-only configuration behavior.

## Test results

Tested with Eclipse Temurin JDK 17.0.19 on Windows.

Client Credentials related tests:

- `AppConfigEdgeTest`: 8/8 passed
- `OAuthClientCredentialsFlowTest`: 3/3 passed

Full unit test suite (`mvn clean package`, using UTF-8 and an English JVM locale):

- Tests run: 234
- Failures: 1
- Errors: 0
- Skipped: 1

The remaining failure is the pre-existing Windows-specific `AppUtilTest.testExec` test. It attempts to execute `echo` directly, but `echo` is a Windows shell built-in rather than a standalone executable.

That test is unchanged by this pull request.

No failures were observed in tests related to this change.

## Manual E2E validation

Validated against a Salesforce org using:

- External Client App
- OAuth 2.0 Client Credentials Flow
- Encrypted client secret
- Windows command-line batch mode
- Existing `process.bat` command
- Bulk API 2.0 query

Result:

- OAuth Client Credentials Flow completed successfully
- Salesforce session established successfully
- API v67.0 operation executed
- 83 Account records extracted
- 83 successes
- 0 errors
- No interactive browser login
- No username/password authentication

## Backward compatibility

This feature is opt-in.

When:

```properties
sfdc.oauth.flow=client_credentials
```

is not configured, Data Loader continues to use the existing authentication behavior.

Existing username/password authentication and interactive OAuth behavior are unchanged.

## Security

- Never commit a Consumer Secret, encrypted secret, key file, access token, or real `config.properties`.
- Keep the encrypted secret and encryption key in separately protected locations where practical.
- Restrict filesystem permissions for the configuration directory and key file.
- Use a dedicated least-privilege integration user.
- Rotate credentials according to your organization's policy.
- Review the patch and build provenance before deploying this unofficial binary.

## Source and license

The exact source change is available in [patches/0001-add-oauth-client-credentials-flow-for-batch-mode.patch](patches/0001-add-oauth-client-credentials-flow-for-batch-mode.patch) and [PR #1666](https://github.com/forcedotcom/dataloader/pull/1666). Build details are recorded in [BUILD_VALIDATION.md](BUILD_VALIDATION.md). The upstream license is reproduced in [LICENSE](LICENSE).
