# php-redis-cli - ドキュメント

最終更新：2026-12-26

> [README](./README.ja.md) に戻る

## 前提条件

- PHP 8.0 以上
- PHP の `redis` 拡張（`ext-redis`）
- Composer
- 接続できる Redis サーバー

## インストール

### Composer を使う

```bash
composer require pardnchiu/redis-cli
```

### ソースから

```bash
git clone https://github.com/pardnio/php-redis-cli.git
cd php-redis-cli
composer install
```

Composer はこのパッケージを abandoned と表示しますが、インストールは完了します。

このパッケージは PSR-4 で `pardnchiu\` を `src/` に対応させています。

## 設定

### 環境変数

| 変数 | 必須 | 既定値 | 説明 |
|----------|----------|---------|-------------|
| `REDIS_HOST` | いいえ | `localhost` | Redis のホスト |
| `REDIS_PORT` | いいえ | `6379` | Redis のポート |
| `REDIS_PASSWORD` | いいえ | `""` | 空でなければ `AUTH` を実行 |

```env
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=your_password
```

値は `$_ENV` から読み取ります。PHP に付属する `php.ini` ではこの配列が空になり、その場合は何も表示されないまま既定値が使われます。`variables_order = "EGPCS"` を設定するか、phpdotenv などのライブラリで `.env` ファイルを読み込んでください。

固定の動作：接続のタイムアウトは 2.5 秒、接続後に `SELECT 0` を実行し、破棄時に `close()` を呼びます。そのため、`RDB` オブジェクトはそれぞれ独自の接続を開きます。リクエストごとに 1 つ作成して共有してください。

## 使い方

### 基本

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use pardnchiu\RDB;

$redis = new RDB();

$redis->set(0, "user:123", "Pardn", 3600);
$name = $redis->get(0, "user:123");

$redis->incr(0, "page_views");
```

### 応用：停止時の代替処理

接続を開けない場合、メソッドは例外をスローしません。`isConnected()` と返される既定値を使って、別のデータソースに切り替えるかどうかを判断します。`RDB` が接続した後に Redis が停止すると、次の呼び出しで `RedisException` がスローされます。

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use pardnchiu\RDB;

function loadProfile(RDB $redis, int $id): array
{
    $key = "profile:$id";

    if ($redis->isConnected()) {
        $cached = $redis->get(1, $key);
        if ($cached !== false && $cached !== null) {
            return json_decode($cached, true);
        }
    }

    $profile = ["id" => $id, "name" => "Pardn"];

    if ($redis->set(1, $key, json_encode($profile), 600) === false) {
        error_log("[Unavailable] redis: profile cache skipped");
    }

    return $profile;
}

print_r(loadProfile(new RDB(), 123));
```

### ハッシュ、リスト、セット

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use pardnchiu\RDB;

$redis = new RDB();

$redis->hset(0, "user:123", "email", "dev@example.com", 3600);
$user = $redis->hgetall(0, "user:123");

$redis->rpush(0, "jobs", "send-mail", 600);
$job = $redis->lpop(0, "jobs");

$redis->sadd(0, "tags:a", "php");
$redis->sadd(0, "tags:b", "php");
$common = $redis->sinter(0, ["tags:a", "tags:b"]);
```

## API リファレンス

すべてのメソッドの第 1 引数 `$db` はデータベース番号で、コマンドの前に `SELECT $db` で選択されます。接続がない場合、各メソッドは「既定値」列の値を返します。サーバーに存在する番号（既定では `0` から `15`）だけを渡してください。`SELECT` が失敗しても、コマンドは直前に選択されていたデータベースで実行されます。

### 接続

| メソッド | シグネチャ | 既定値 | 説明 |
|--------|-----------|---------|-------------|
| コンストラクター | `__construct()` | - | 環境変数を使って接続を開きます。失敗は `error_log` にだけ書き込まれます |
| `isConnected` | `isConnected(): bool` | - | 接続を保持しているかどうか |
| `info` | `info(): ?array` | `null` | `INFO` |

### 文字列とカウンター

| メソッド | シグネチャ | 既定値 |
|--------|-----------|---------|
| `get` | `get($db, $key)` | `null` |
| `set` | `set($db, $key, $content, $expire = null)` | `false` |
| `delete` | `delete($db, $key)` | `false` |
| `exists` | `exists($db, $key)` | `false` |
| `ttl` | `ttl($db, $key)` | `-1` |
| `keys` | `keys($db, $pattern = "*")` | `[]` |
| `incr` | `incr($db, $key)` | `null` |
| `decr` | `decr($db, $key)` | `null` |
| `append` | `append($db, $key, $value)` | `null` |
| `mget` | `mget($db, $keys)` | `[]` |
| `mset` | `mset($db, $keyValues)` | `false` |
| `flushdb` | `flushdb($db)` | `false` |

### ハッシュ

| メソッド | シグネチャ | 既定値 |
|--------|-----------|---------|
| `hget` | `hget($db, $key, $field)` | `null` |
| `hset` | `hset($db, $key, $field, $value, $expire = null)` | `false` |
| `hgetall` | `hgetall($db, $key)` | `[]` |

### リスト

| メソッド | シグネチャ | 既定値 |
|--------|-----------|---------|
| `lpush` | `lpush($db, $key, $value, $expire = null)` | `null` |
| `rpush` | `rpush($db, $key, $value, $expire = null)` | `null` |
| `lpop` | `lpop($db, $key)` | `null` |
| `rpop` | `rpop($db, $key)` | `null` |
| `llen` | `llen($db, $key)` | `0` |

### セット

| メソッド | シグネチャ | 既定値 |
|--------|-----------|---------|
| `sadd` | `sadd($db, $key, $member, $expire = null)` | `null` |
| `srem` | `srem($db, $key, $member)` | `null` |
| `smembers` | `smembers($db, $key)` | `[]` |
| `scard` | `scard($db, $key)` | `0` |
| `sismember` | `sismember($db, $key, $member)` | `false` |
| `sinter` | `sinter($db, $keys)` | `[]` |
| `sunion` | `sunion($db, $keys)` | `[]` |
| `sdiff` | `sdiff($db, $keys)` | `[]` |

`$expire` を取る書き込みメソッドは、書き込みの後にキー全体に対して `EXPIRE $expire` を実行します。

***

©️ 2024 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
