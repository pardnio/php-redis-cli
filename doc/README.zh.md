最後更新：2026-12-26

> [!NOTE]
> 此 README 由 [SKILL](https://github.com/agenvoy/skill-readme-generate) 生成。

> [!WARNING]
> **已於 2026-10-30 封存。** php-redis-cli 不再維護，最終版本為 `v1.0.0`；`composer require pardnchiu/redis-cli` 仍可使用，但不再發布新功能、錯誤修正或安全性更新，也不再受理 issue 與 pull request。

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
<a href="../README.md">English</a> · <strong>繁體中文</strong> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="https://php-redis-cli.pardn.io/zh/">文件</a>
</p>

***

> PHP Redis 客戶端，具備逐次指定資料庫、寫入時設定過期與無法連線時的安全預設值

## 目錄

- [功能特點](#功能特點)
- [架構](#架構)
- [授權](#授權)
- [Author](#author)

## 功能特點

> `composer require pardnchiu/redis-cli` · [完整文件](./doc.zh.md)

- **連線失敗不中斷服務** — 連線或登入失敗只寫入 error_log，所有方法改回傳 false、空陣列或 0 等安全預設值，呼叫端可據此降級。
- **自動重新連線** — 連線失敗後每次呼叫都會再試一次，長時間執行的腳本在 Redis 恢復後即可繼續運作。
- **逐次指定資料庫** — 每個方法的第一個參數即 DB 編號，單一實例即可操作多個邏輯資料庫。
- **寫入時一併設定 TTL** — 字串、雜湊、清單與集合的寫入方法都能直接帶入過期秒數，免去額外的 EXPIRE 呼叫。
- **常用資料型別全覆蓋** — 字串、計數器、雜湊、清單、集合運算與批次讀寫皆以一致的方法簽章提供。

## 架構

> [完整架構](./architecture.zh.md)

```mermaid
graph TB
    A[呼叫端] --> B[pardnchiu\RDB]
    ENV[REDIS_HOST / PORT / PASSWORD] --> C[getConnection]
    B --> C
    C -->|成功| D[exec: select db + 指令]
    C -->|失敗| E[安全預設值]
    D --> F[(Redis)]
```

## 授權

本專案採用 [MIT LICENSE](../LICENSE)。

## Author

Just [open an issue](https://github.com/pardnio/php-redis-cli/issues/new) to share an idea.

<a href="https://github.com/pardnio/php-redis-cli/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=pardnio/php-redis-cli&cache_bust=2026-12-26" alt="php-redis-cli contributors" />
</a>

***

©️ 2024 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
