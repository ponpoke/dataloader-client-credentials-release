# Salesforce Data Loader — OAuth Client Credentials対応版

> [!IMPORTANT]
> これはSalesforce Data Loaderの**非公式な改変ビルド**です。Salesforce公式リリースではなく、Salesforceによるサポート対象でもありません。

- ベース: Salesforce Data Loader v67.0.0
- 本家: [forcedotcom/dataloader](https://github.com/forcedotcom/dataloader)
- 本家への提案: [PR #1666](https://github.com/forcedotcom/dataloader/pull/1666)
- English guide: [README.md](README.md)

## ダウンロードとインストール

1. [最新のGitHub Release](https://github.com/ponpoke/dataloader-client-credentials-release/releases/latest)からZIPと `.sha256` ファイルをダウンロードします。
2. ダウンロードしたZIPを検証します。

   ```powershell
   Get-FileHash .\dataloader-client-credentials-v67.0.0.zip -Algorithm SHA256
   ```

3. 出力値が `dataloader-client-credentials-v67.0.0.zip.sha256` の値と一致することを確認します。
4. ZIPを展開します。
5. 展開したフォルダーの `install.bat` を実行します。
6. 通常のData Loaderと同様にインストールを完了します。
7. インストール先で `encrypt.bat` と `process.bat` があるData Loaderの `bin` フォルダーを確認します。

必要条件:

- Java 17以上
- OAuth Client Credentials Flowを有効化したSalesforce External Client App
- バッチジョブに必要な権限を持つ専用のRun As／Integration User

パッケージには本家由来の `install.command` も残していますが、この改変認証フローの手動検証はWindowsコマンドライン・バッチモードでのみ実施しています。

## 概要

External Client Appの資格情報を使用して、Data Loaderのコマンドライン・バッチモードにOAuth 2.0 Client Credentials Flowを追加します。

[forcedotcom/dataloader#1658](https://github.com/forcedotcom/dataloader/issues/1658)に対応する提案です。

## 背景

Data Loaderのコマンドライン・バッチモードは、現在username/password認証または対話型OAuth認証を使用します。

無人のservice-to-serviceバッチジョブでは、対話型のブラウザー認証は適しません。この変更は、既存の認証動作をデフォルトで維持しながら、明示的に選択できるOAuth 2.0 Client Credentials Flowを追加します。

## 設定概要

次の設定で有効化します。

```properties
sfdc.oauth.flow=client_credentials

sfdc.oauth.Production.eca.clientid=<client-id>
sfdc.oauth.Production.eca.clientsecret=<encrypted-client-secret>

process.encryptionKeyFile=<key-file>
```

既存のExternal Client App設定とData Loaderの暗号化機構を再利用します。

`sfdc.oauth.flow` を指定しない場合、既存の認証動作は変わりません。

空でない未対応のOAuth flow値を指定すると、設定エラーとして拒否されます。

## セットアップと使い方

### 1. External Client Appを作成する

Salesforce Setupで次の操作を行います。

1. **External Client App Manager**へ移動します。
2. **New External Client App**をクリックします。
3. アプリケーションの基本情報を設定します。
4. OAuthを有効化します。
5. `api` OAuth scopeを追加します。
6. **Client Credentials Flow**を有効化します。

設定例:

- **OAuth Scope**: `Manage user data via APIs (api)`
- **Enable Client Credentials Flow**: Enabled

OAuth設定時にcallback URLの入力を求められる場合がありますが、Client Credentials Flow自体ではそのURLを使用しません。

### 2. Client Credentialsポリシーを設定する

External Client Appを開き、ポリシーを次のように設定します。

- **Enable Client Credentials Flow**: Enabled
- **Run As**: Data Loaderの実行主体となるSalesforceユーザーを選択
- **IP Relaxation**: 組織のセキュリティポリシーに従って設定

Data Loaderの処理は、設定した**Run As**ユーザーの権限で実行されます。

そのため、このユーザーにはData Loader処理に必要なオブジェクト、項目、操作の各権限が必要です。

### 3. Client Credentialsを取得する

External Client Appの設定から次を取得します。

- Consumer Key
- Consumer Secret

Consumer KeyはClient IDとして使用します。

Consumer Secretは `config.properties` に保存する前に、Data Loader既存の `encrypt.bat` で暗号化します。

### 4. 暗号鍵を作成する

Data Loaderの `bin` フォルダーで実行します。

```powershell
.\encrypt.bat -k "C:\Users\username\dataloaderconfig\dataloader.key"
```

このコマンドでConsumer Secretを保護するための暗号鍵を作成します。

鍵ファイルは安全に保管し、ソース管理には絶対に登録しないでください。

### 5. Consumer Secretを暗号化する

Consumer Secretを暗号化します。

```powershell
.\encrypt.bat -e "YOUR_CONSUMER_SECRET" "C:\Users\username\dataloaderconfig\dataloader.key"
```

表示された暗号化済み文字列を `config.properties` にコピーします。

暗号化するのはConsumer Secretだけです。Consumer Keyはそのまま保存します。

### 6. `config.properties` を設定する

Productionの例:

```properties
sfdc.oauth.flow=client_credentials
sfdc.oauth.environment=Production

sfdc.oauth.Production.eca.clientid=YOUR_CONSUMER_KEY
sfdc.oauth.Production.eca.clientsecret=YOUR_ENCRYPTED_CONSUMER_SECRET

process.encryptionKeyFile=C:/Users/username/dataloaderconfig/dataloader.key
sfdc.endpoint=https://login.salesforce.com
```

コピー用ファイルは [examples/config.properties.production.example](examples/config.properties.production.example) にあります。

Javaの `.properties` ファイルでは、Windowsパスにも `/` を使用することを推奨します。

バックスラッシュを使う場合は、次のようにエスケープする必要があります。

```properties
process.encryptionKeyFile=C:\\Users\\username\\dataloaderconfig\\dataloader.key
```

Client Credentials Flowでは、`sfdc.username` と `sfdc.password` は不要です。

Sandboxでは、Sandbox用の設定名とendpointを使用します。

```properties
sfdc.oauth.flow=client_credentials
sfdc.oauth.environment=Sandbox

sfdc.oauth.Sandbox.eca.clientid=YOUR_CONSUMER_KEY
sfdc.oauth.Sandbox.eca.clientsecret=YOUR_ENCRYPTED_CONSUMER_SECRET

process.encryptionKeyFile=C:/Users/username/dataloaderconfig/dataloader.key
sfdc.endpoint=https://test.salesforce.com
```

コピー用ファイルは [examples/config.properties.sandbox.example](examples/config.properties.sandbox.example) にあります。

認証設定は共通の `config.properties` に置けます。Account抽出の例は [examples/process-conf.xml.example](examples/process-conf.xml.example) にあります。出力パス、SOQL、オブジェクト、処理内容を環境に合わせて変更してください。

同じプロパティが `process-conf.xml` と `config.properties` の両方にある場合、process側の値が優先されます。Client Credentials Flowを使う処理からは、古い `sfdc.username` と `sfdc.password` の上書き設定を削除してください。

### 7. 既存のバッチ処理を実行する

既存のData Loaderコマンドライン呼び出し方法は変わりません。

```powershell
.\process.bat "C:\Users\username\dataloaderconfig" accountInsert
```

例えば、抽出処理は次のように実行できます。

```powershell
.\process.bat "C:\Users\username\dataloaderconfig" csvAccountExtractProcess
```

第2引数は `process-conf.xml` のbean IDと一致させます。同梱の[設定例](examples/process-conf.xml.example)では `accountExtractProcess` を使用しています。

```powershell
.\process.bat "C:\Users\username\dataloaderconfig" accountExtractProcess
```

認証に成功するとログに次のメッセージが出力されます。

```text
OAuth Client Credentials Flow completed successfully using External Client App
```

その後、通常のSalesforceセッション確立処理が続きます。

ブラウザーによる対話ログインやusername/password認証は不要です。

## 実装内容

- read-only設定として `sfdc.oauth.flow=client_credentials` を追加
- 既存のExternal Client App Client IDと暗号化済みClient Secret設定を再利用
- 設定したClient CredentialsをSalesforce OAuth token endpointでaccess tokenへ交換
- 返されたaccess tokenとinstance URLを既存のData Loaderセッション処理へ受け渡し
- Client Credentials Flowを明示的に選択した場合だけusername/password必須チェックを除外
- 未対応の明示的なOAuth flow値を拒否
- `sfdc.oauth.flow` 未設定時は既存の認証動作を維持
- token交換成功、Client Secret不足、token要求拒否、read-only設定動作のテストを追加

## テスト結果

Windows上のEclipse Temurin JDK 17.0.19でテストしました。

Client Credentials関連テスト:

- `AppConfigEdgeTest`: 8/8成功
- `OAuthClientCredentialsFlowTest`: 3/3成功

全ユニットテスト（UTF-8および英語JVM localeで `mvn clean package` を実行）:

- 実行: 234
- 失敗: 1
- エラー: 0
- スキップ: 1

残った失敗は、既存のWindows固有テスト `AppUtilTest.testExec` です。このテストはWindows shell組み込みの `echo` を独立した実行ファイルとして起動しようとします。

このテストは本変更では変更していません。

本変更に関連するテストの失敗はありませんでした。

## 手動E2E検証

実Salesforce組織で次の構成を使用して検証しました。

- External Client App
- OAuth 2.0 Client Credentials Flow
- 暗号化済みClient Secret
- Windowsコマンドライン・バッチモード
- 既存の `process.bat` コマンド
- Bulk API 2.0 query

結果:

- OAuth Client Credentials Flow成功
- Salesforceセッション確立成功
- API v67.0の処理を実行
- Account 83件を抽出
- 成功83件
- エラー0件
- 対話型ブラウザーログインなし
- username/password認証なし

## 後方互換性

この機能は明示的に選択した場合だけ有効です。

```properties
sfdc.oauth.flow=client_credentials
```

を設定しない場合、Data Loaderは既存の認証動作を継続します。

既存のusername/password認証と対話型OAuth認証は変更されません。

## セキュリティ

- Consumer Secret、暗号化済みSecret、鍵ファイル、access token、実際の `config.properties` をGitへ登録しないでください。
- 可能であれば暗号化済みSecretと暗号鍵を別々に保護してください。
- 設定フォルダーと鍵ファイルのアクセス権を制限してください。
- 専用の最小権限Integration Userを使用してください。
- 組織のポリシーに従って資格情報をローテーションしてください。
- 非公式バイナリを導入する前にpatchとビルド由来を確認してください。

## ソースとライセンス

正確なソース差分は [patches/0001-add-oauth-client-credentials-flow-for-batch-mode.patch](patches/0001-add-oauth-client-credentials-flow-for-batch-mode.patch) と [PR #1666](https://github.com/forcedotcom/dataloader/pull/1666) で確認できます。ビルドの詳細は [BUILD_VALIDATION.md](BUILD_VALIDATION.md) に記録しています。本家のライセンスは [LICENSE](LICENSE) に収録しています。
