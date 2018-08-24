### SpringBootの学習

SpringBootの学習として次のテキストを教本とした。<br>
「はじめてのSpring Boot [改訂版] 槙 俊明 著（工学社）」

***

### 「付録 ソフトのインストール方法」について
「読者の作業時点での最新バージョンを使用」と推奨されているが、最新版だと本に記載のコードがそのまま動作しない場合があった。<br>
実際にコーディングを行い、動作確認を行った環境は次の通り。<br>
* Java SE 8 (java version "1.8.0_172")
* Spring Tool Suite Version: 3.9.4.RELEASE (Eclipse Oxygen.3aがベース)　※日本語化プラグインを適用した。
* Lombok v1.18.2 "Envious Ferret"

また、新規プロジェクト作成時、pom.xmlのparentタグ設定内のバージョン番号を変更した。

`<parent>`<br>
`    <groupId>org.springframework.boot</groupId>`<br>
`    <artifactId>spring-boot-starter-parent</artifactId>`<br>
`    <version>1.5.14.RELEASE</version>`<br>
`</parent>`<br>

