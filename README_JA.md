# Salesforce Data Loader — OAuth Client Credentials対応版

> [!IMPORTANT]
> これはSalesforce Data Loaderの**非公式な改変ビルド**です。Salesforce公式リリースではなく、Salesforceによるサポート対象でもありません。

Salesforce Data Loaderのコマンドライン・バッチモードで、OAuth 2.0 Client Credentials Flowを利用できるようにした配布版です。

- ベース: Salesforce Data Loader v67.0.0
- 本家: [forcedotcom/dataloader](https://github.com/forcedotcom/dataloader)
- 本家への提案: [forcedotcom/dataloader#1666](https://github.com/forcedotcom/dataloader/pull/1666)
- English: [README.md](README.md)

## ダウンロード

[最新のGitHub Release](https://github.com/ponpoke/dataloader-client-credentials-release/releases/latest)から次の3ファイルをダウンロードしてください。

- `dataloader-client-credentials-v67.0.0.zip`
- `dataloader-client-credentials-v67.0.0.zip.sha256`
- `dataloader-client-credentials-v67.0.0.zip.md5`

整合性確認にはSHA-256を使用してください。MD5は互換性のためだけに掲載しています。

## 必要条件

- Java 17以上
- OAuth Client Credentials Flowを有効化したSalesforce External Client App
- 必要最小限の権限を持つ専用のRun As／Integration User
- Data Loaderのコマンドライン・バッチ設定

記載している実環境テストは、WindowsとEclipse Temurin 17.0.19で実施しました。

## Windowsへのインストール

1. ReleaseのZIPをダウンロードして展開します。
2. 必要に応じてSHA-256を確認します。

   ```powershell
   Get-FileHash .\dataloader-client-credentials-v67.0.0.zip -Algorithm SHA256
   ```

3. 展開したフォルダーの `install.bat` を実行します。
4. 通常のData Loaderと同じようにインストールを完了します。
5. インストール先から `encrypt.bat` と `process.bat` がある `bin` フォルダーを確認します。

上流版由来の `install.command` も同梱していますが、この改変認証フローの手動E2E検証はWindowsバッチモードでのみ実施しています。

## Salesforce側の準備

SalesforceでExternal Client Appを作成し、無人API実行用に設定します。

1. OAuthを有効化します。
2. Data Loaderの処理に必要なOAuth scopeだけを許可します。
3. Client Credentials Flowを有効化します。
4. Run As Userを設定します。
5. Consumer Key（Client ID）とConsumer Secretを取得します。

Salesforceの画面や名称は更新される可能性があります。現在のSalesforceドキュメントと組織のセキュリティポリシーに従ってください。

## Consumer Secretの暗号化

インストールしたData Loaderの `bin` フォルダーで実行します。

鍵ファイルを作成します。

```bat
encrypt.bat -k "C:\Users\username\dataloaderconfig\dataloader.key"
```

Consumer Secretを暗号化します。

```bat
encrypt.bat -e "YOUR_CONSUMER_SECRET" "C:\Users\username\dataloaderconfig\dataloader.key"
```

表示された暗号化済み文字列を `config.properties` に設定します。平文のConsumer Secretは保存しないでください。

## Production設定

[examples/config.properties.production.example](examples/config.properties.production.example)を非公開の設定フォルダーへコピーし、ファイル名を `config.properties` にしてプレースホルダーを置換します。

```properties
sfdc.oauth.flow=client_credentials
sfdc.oauth.environment=Production
sfdc.oauth.Production.eca.clientid=YOUR_CONSUMER_KEY
sfdc.oauth.Production.eca.clientsecret=YOUR_ENCRYPTED_CONSUMER_SECRET
process.encryptionKeyFile=C:/Users/username/dataloaderconfig/dataloader.key
sfdc.endpoint=https://login.salesforce.com
```

`.properties` 内のWindowsパスには `/` を使用してください。

## Sandbox設定

[examples/config.properties.sandbox.example](examples/config.properties.sandbox.example)を使用します。

```properties
sfdc.oauth.flow=client_credentials
sfdc.oauth.environment=Sandbox
sfdc.oauth.Sandbox.eca.clientid=YOUR_CONSUMER_KEY
sfdc.oauth.Sandbox.eca.clientsecret=YOUR_ENCRYPTED_CONSUMER_SECRET
process.encryptionKeyFile=C:/Users/username/dataloaderconfig/dataloader.key
sfdc.endpoint=https://test.salesforce.com
```

## バッチ処理の設定

認証設定は共通の `config.properties` に置けるため、既存ジョブへ認証項目を追加する必要は基本的にありません。

[examples/process-conf.xml.example](examples/process-conf.xml.example)にAccount抽出例があります。出力パス、SOQL、オブジェクト、処理内容を環境に合わせて変更してください。

同じプロパティが `process-conf.xml` と `config.properties` の両方にある場合、process側の値が優先されます。Client Credentials Flowを使用する処理からは、古い `sfdc.username` と `sfdc.password` の上書き設定を削除してください。

## 実行

インストールしたData Loaderの `bin` フォルダーで実行します。

```bat
process.bat "C:\Users\username\dataloaderconfig" accountExtractProcess
```

`sfdc.oauth.flow=client_credentials` が設定されている場合、External Client Appの資格情報でaccess tokenを取得し、返されたtokenとinstance URLを既存のData Loader APIセッション処理へ渡します。

## 後方互換性

- `sfdc.oauth.flow` 未設定: 既存の認証動作を維持
- `sfdc.oauth.flow=client_credentials`: Client Credentials Flowを使用
- その他の空でない値: 明示的な設定エラー

この変更は無人のコマンドライン・バッチ実行用です。新しい対話型UIログイン方式は追加しません。

## セキュリティ

- Consumer Secret、暗号化済みSecret、鍵ファイル、access token、実際の `config.properties` をGitへ登録しないでください。
- 可能であれば暗号化済みSecretと暗号鍵を別々に保護してください。
- 設定フォルダーと鍵ファイルのアクセス権を制限してください。
- 専用の最小権限Integration Userを使用してください。
- 組織のポリシーに従って資格情報をローテーションしてください。
- 非公式バイナリを導入する前にpatchとビルド由来を確認してください。

## 検証結果

Windows／Eclipse Temurin JDK 17.0.19での自動テスト:

- `AppConfigEdgeTest`: 8/8成功
- `OAuthClientCredentialsFlowTest`: 3/3成功
- 全体: 234件実行、失敗1、エラー0、スキップ1
- 残った未変更テスト `AppUtilTest.testExec` は、Windowsの組み込みコマンド `echo` を独立した実行ファイルとして起動する既存のWindows固有失敗です。

実Salesforce組織でのE2E検証:

- External Client Appと暗号化済みConsumer Secret
- Windowsの `process.bat`
- Bulk API 2.0によるAccount query
- ブラウザログインおよびusername/password認証なしでOAuthセッション確立
- 83件抽出、83件成功、エラー0件

由来と詳細は [BUILD_VALIDATION.md](BUILD_VALIDATION.md) を参照してください。

## ソースとライセンス

正確なソース差分は [patches](patches/) および [PR #1666](https://github.com/forcedotcom/dataloader/pull/1666) で確認できます。Salesforce Data Loader本家のライセンスを [LICENSE](LICENSE) に収録しています。
