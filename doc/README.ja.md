最終更新：2026-12-26

> [!NOTE]
> この README は [SKILL](https://github.com/agenvoy/skill-readme-generate) によって生成されました。

> [!WARNING]
> **2026-10-30 にアーカイブしました。** php-redis-cli の保守は終了しています。最終リリースは `v1.0.0` です。`composer require pardnchiu/redis-cli` は引き続き利用できますが、新機能、バグ修正、セキュリティ更新は公開されず、issue と pull request も受け付けません。

***

<p align="center">
<strong>REDIS DOWN? YOUR APP KEEPS RUNNING!</strong>
</p>

<p align="center">
<a href="https://packagist.org/packages/pardnchiu/redis-cli"><img src="https://img.shields.io/packagist/v/pardnchiu/redis-cli?include_prereleases&style=for-the-badge" alt="Packagist"></a>
<a href="https://packagist.org/packages/pardnchiu/redis-cli"><img src="https://img.shields.io/packagist/dt/pardnchiu/redis-cli?include_prereleases&style=for-the-badge" alt="Downloads"></a>
<a href="https://packagist.org/packages/pardnchiu/redis-cli"><img src="https://img.shields.io/packagist/l/pardnchiu/redis-cli?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

<p align="center">
<a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <strong>日本語</strong> · <a href="./README.ko.md">한국어</a> · <a href="https://php-redis-cli.pardn.io/ja/">ドキュメント</a>
</p>

***

> 呼び出しごとのデータベース選択、書き込み時の有効期限、接続できないときの安全な既定値を備えた PHP Redis クライアント

## 目次

- [機能](#機能)
- [アーキテクチャ](#アーキテクチャ)
- [ライセンス](#ライセンス)
- [Author](#author)

## 機能

> `composer require pardnchiu/redis-cli` · [ドキュメント](./doc.ja.md)

- **接続に失敗しても止まらない** — 接続やログインの失敗は error_log に書き込むだけで、どのメソッドも false、空の配列、0 などの安全な既定値を返すため、呼び出し側で代替処理に切り替えられます。
- **自動で再接続** — 接続に失敗した後は呼び出しのたびに再試行するため、長時間動くスクリプトも Redis が復旧すれば元に戻ります。
- **呼び出しごとにデータベースを選択** — 各メソッドの第 1 引数がデータベース番号なので、1 つのインスタンスで複数の論理データベースを扱えます。
- **書き込み時に TTL を設定** — 文字列、ハッシュ、リスト、セットの書き込みメソッドは有効期限の秒数を受け取るため、EXPIRE を別に呼ぶ必要がありません。
- **よく使うデータ型に対応** — 文字列、カウンター、ハッシュ、リスト、集合演算、一括の読み書きを、統一されたメソッドの形で使えます。

## アーキテクチャ

> [アーキテクチャの詳細](./architecture.ja.md)

```mermaid
graph TB
    A[呼び出し元] --> B[pardnchiu\RDB]
    ENV[REDIS_HOST / PORT / PASSWORD] --> C[getConnection]
    B --> C
    C -->|成功| D[exec: select db + コマンド]
    C -->|失敗| E[安全な既定値]
    D --> F[(Redis)]
```

## ライセンス

このプロジェクトは [MIT LICENSE](../LICENSE) で公開しています。

## Author

Just [open an issue](https://github.com/pardnio/php-redis-cli/issues/new) to share an idea.

<a href="https://github.com/pardnio/php-redis-cli/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=pardnio/php-redis-cli&cache_bust=2026-12-26" alt="php-redis-cli contributors" />
</a>

***

©️ 2024 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
