# Salesforce Data Loader — OAuth Client Credentials build

> [!IMPORTANT]
> This is an **unofficial modified build** of Salesforce Data Loader. It is not an official Salesforce release and is not supported by Salesforce.

This distribution adds OAuth 2.0 Client Credentials Flow support to Salesforce Data Loader command-line batch mode.

- Base version: Salesforce Data Loader v67.0.0
- Upstream project: [forcedotcom/dataloader](https://github.com/forcedotcom/dataloader)
- Upstream contribution: [forcedotcom/dataloader#1666](https://github.com/forcedotcom/dataloader/pull/1666)
- Japanese documentation: [README_JA.md](README_JA.md)

## Download

Download the ZIP and checksum files from the [latest GitHub Release](https://github.com/ponpoke/dataloader-client-credentials-release/releases/latest).

Release assets:

- `dataloader-client-credentials-v67.0.0.zip`
- `dataloader-client-credentials-v67.0.0.zip.sha256`
- `dataloader-client-credentials-v67.0.0.zip.md5`

The MD5 file is supplied only for compatibility. Use SHA-256 to verify integrity.

## Requirements

- Java 17 or later
- A Salesforce External Client App with OAuth Client Credentials Flow enabled
- A dedicated Run As / integration user with only the required permissions
- Data Loader command-line batch configuration

The documented end-to-end validation was performed on Windows with Eclipse Temurin 17.0.19.

## Install on Windows

1. Download and extract the release ZIP.
2. Optionally verify its SHA-256 checksum:

   ```powershell
   Get-FileHash .\dataloader-client-credentials-v67.0.0.zip -Algorithm SHA256
   ```

3. Run `install.bat` from the extracted directory.
4. Complete the normal Data Loader installation.
5. Locate the installed Data Loader `bin` directory containing `encrypt.bat` and `process.bat`.

The package also retains the upstream `install.command`, but this modified authentication flow has been manually validated only with Windows command-line batch mode.

## Configure Salesforce

In Salesforce, create an External Client App and configure it for unattended API access:

1. Enable OAuth.
2. Grant only the OAuth scopes required for the intended Data Loader operations.
3. Enable Client Credentials Flow.
4. Configure the Run As user.
5. Record the Consumer Key (client ID) and Consumer Secret.

Salesforce labels and setup screens can change. Follow the current Salesforce documentation and your organization's security policies.

## Encrypt the Consumer Secret

Run these commands from the installed Data Loader `bin` directory.

Create a key file:

```bat
encrypt.bat -k "C:\Users\username\dataloaderconfig\dataloader.key"
```

Encrypt the Consumer Secret:

```bat
encrypt.bat -e "YOUR_CONSUMER_SECRET" "C:\Users\username\dataloaderconfig\dataloader.key"
```

Store the encrypted output in `config.properties`. Do not store the plaintext Consumer Secret there.

## Production configuration

Copy [examples/config.properties.production.example](examples/config.properties.production.example) to your private Data Loader configuration directory as `config.properties`, then replace only the placeholders.

```properties
sfdc.oauth.flow=client_credentials
sfdc.oauth.environment=Production
sfdc.oauth.Production.eca.clientid=YOUR_CONSUMER_KEY
sfdc.oauth.Production.eca.clientsecret=YOUR_ENCRYPTED_CONSUMER_SECRET
process.encryptionKeyFile=C:/Users/username/dataloaderconfig/dataloader.key
sfdc.endpoint=https://login.salesforce.com
```

Use forward slashes for Windows paths inside `.properties` files.

## Sandbox configuration

Use [examples/config.properties.sandbox.example](examples/config.properties.sandbox.example):

```properties
sfdc.oauth.flow=client_credentials
sfdc.oauth.environment=Sandbox
sfdc.oauth.Sandbox.eca.clientid=YOUR_CONSUMER_KEY
sfdc.oauth.Sandbox.eca.clientsecret=YOUR_ENCRYPTED_CONSUMER_SECRET
process.encryptionKeyFile=C:/Users/username/dataloaderconfig/dataloader.key
sfdc.endpoint=https://test.salesforce.com
```

## Configure a batch process

Authentication settings can remain in the shared `config.properties`. Existing job definitions generally do not need authentication entries.

An extract example is provided in [examples/process-conf.xml.example](examples/process-conf.xml.example). Adjust the output path, SOQL, object, and operation for your environment.

If the same property exists in `process-conf.xml` and `config.properties`, the process-level value takes precedence. Remove old `sfdc.username` and `sfdc.password` overrides from the selected process when using Client Credentials Flow.

## Run

From the installed Data Loader `bin` directory:

```bat
process.bat "C:\Users\username\dataloaderconfig" accountExtractProcess
```

When `sfdc.oauth.flow=client_credentials` is set, Data Loader obtains an access token with the configured External Client App credentials and passes the returned token and instance URL to its existing API session handling.

## Compatibility

- No `sfdc.oauth.flow`: existing authentication behavior remains unchanged.
- `sfdc.oauth.flow=client_credentials`: Client Credentials Flow is used.
- Any other non-empty value: configuration fails explicitly.

This change targets unattended command-line batch execution. It does not add a new interactive UI login option.

## Security

- Never commit a Consumer Secret, encrypted secret, key file, access token, or real `config.properties`.
- Keep the encrypted secret and encryption key in separately protected locations where practical.
- Restrict filesystem permissions for the configuration directory and key file.
- Use a dedicated least-privilege integration user.
- Rotate credentials according to your organization's policy.
- Review the patch and build provenance before deploying this unofficial binary.

## Validation

Automated validation with Eclipse Temurin JDK 17.0.19 on Windows:

- `AppConfigEdgeTest`: 8/8 passed
- `OAuthClientCredentialsFlowTest`: 3/3 passed
- Full unit suite: 234 run, 1 failure, 0 errors, 1 skipped
- The remaining unchanged failure is `AppUtilTest.testExec`, which attempts to execute the Windows shell built-in `echo` as a standalone executable.

Manual end-to-end validation against a Salesforce org:

- External Client App and encrypted Consumer Secret
- Windows `process.bat` batch execution
- Bulk API 2.0 Account query
- OAuth session established without browser login or username/password authentication
- 83 records extracted, 83 successes, 0 errors

See [BUILD_VALIDATION.md](BUILD_VALIDATION.md) for provenance and detailed validation notes.

## Source and license

The exact source change is available under [patches](patches/) and in [PR #1666](https://github.com/forcedotcom/dataloader/pull/1666). Salesforce Data Loader's upstream license is reproduced in [LICENSE](LICENSE).
