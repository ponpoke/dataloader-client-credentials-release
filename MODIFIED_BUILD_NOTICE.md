# Modified build notice

This is an unofficial modified distribution based on Salesforce Data Loader v67.0.0.

It adds OAuth 2.0 Client Credentials Flow support for unattended command-line batch mode. Production-code changes are limited to:

- `com.salesforce.dataloader.config.AppConfig`
- `com.salesforce.dataloader.process.ProcessRunner`
- `com.salesforce.dataloader.util.OAuthClientCredentialsFlow` (new)

The original outer ZIP signature metadata cannot represent this modified artifact and is not included. This distribution must not be represented as an official Salesforce-signed binary.

No new runtime dependency was added by the Client Credentials implementation.

Source change:

- [forcedotcom/dataloader#1666](https://github.com/forcedotcom/dataloader/pull/1666)
- [patches/0001-add-oauth-client-credentials-flow-for-batch-mode.patch](patches/0001-add-oauth-client-credentials-flow-for-batch-mode.patch)
