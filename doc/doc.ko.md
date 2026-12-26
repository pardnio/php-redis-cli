# php-redis-cli - 문서

최종 업데이트: 2026-12-26

> [README](./README.ko.md)로 돌아가기

## 사전 요구 사항

- PHP 8.0 이상
- PHP `redis` 확장(`ext-redis`)
- Composer
- 접속할 수 있는 Redis 서버

## 설치

### Composer 사용

```bash
composer require pardnchiu/redis-cli
```

### 소스에서 설치

```bash
git clone https://github.com/pardnio/php-redis-cli.git
cd php-redis-cli
composer install
```

Composer는 이 패키지를 abandoned로 표시하지만 설치는 완료됩니다.

이 패키지는 PSR-4로 `pardnchiu\` 네임스페이스를 `src/` 디렉터리에 대응시킵니다.

## 설정

### 환경 변수

| 변수 | 필수 | 기본값 | 설명 |
|----------|----------|---------|-------------|
| `REDIS_HOST` | 아니요 | `localhost` | Redis 호스트 |
| `REDIS_PORT` | 아니요 | `6379` | Redis 포트 |
| `REDIS_PASSWORD` | 아니요 | `""` | 비어 있지 않으면 `AUTH` 실행 |

```env
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=your_password
```

값은 `$_ENV` 배열에서 읽습니다. PHP에 포함된 `php.ini` 파일은 이 배열을 비워 두며, 그러면 아무 메시지 없이 기본값이 사용됩니다. `variables_order = "EGPCS"` 값을 설정하거나 phpdotenv 같은 라이브러리로 `.env` 파일을 불러오세요.

고정 동작: 연결 타임아웃은 2.5초이고, 연결 후 `SELECT 0` 명령을 실행하며, 소멸할 때 `close()` 메서드를 호출합니다. 따라서 `RDB` 객체는 각각 자체 연결을 엽니다. 요청마다 하나를 만들어 공유하세요.

## 사용법

### 기본

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use pardnchiu\RDB;

$redis = new RDB();

$redis->set(0, "user:123", "Pardn", 3600);
$name = $redis->get(0, "user:123");

$redis->incr(0, "page_views");
```

### 고급: 장애 시 대체 처리

연결을 열 수 없어도 메서드는 예외를 던지지 않습니다. `isConnected()` 결과와 반환된 기본값으로 다른 데이터 소스를 사용할지 판단하세요. `RDB` 객체가 연결된 뒤 Redis가 멈추면 다음 호출에서 `RedisException` 예외가 발생합니다.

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

### 해시, 리스트, 집합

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

## API 레퍼런스

모든 메서드의 첫 번째 인수 `$db`에는 데이터베이스 번호를 전달하며, 명령 전에 `SELECT $db` 명령으로 선택합니다. 연결이 없으면 각 메서드는 "기본값" 열의 값을 반환합니다. 서버에 있는 번호(기본적으로 `0`부터 `15`까지)만 전달하세요. `SELECT` 명령이 실패해도 원래 명령은 이전에 선택된 데이터베이스에서 실행됩니다.

### 연결

| 메서드 | 시그니처 | 기본값 | 설명 |
|--------|-----------|---------|-------------|
| 생성자 | `__construct()` | - | 환경 변수로 연결을 엽니다. 실패는 `error_log`에만 기록됩니다 |
| `isConnected` | `isConnected(): bool` | - | 연결을 가지고 있는지 여부 |
| `info` | `info(): ?array` | `null` | `INFO` |

### 문자열과 카운터

| 메서드 | 시그니처 | 기본값 |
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

### 해시

| 메서드 | 시그니처 | 기본값 |
|--------|-----------|---------|
| `hget` | `hget($db, $key, $field)` | `null` |
| `hset` | `hset($db, $key, $field, $value, $expire = null)` | `false` |
| `hgetall` | `hgetall($db, $key)` | `[]` |

### 리스트

| 메서드 | 시그니처 | 기본값 |
|--------|-----------|---------|
| `lpush` | `lpush($db, $key, $value, $expire = null)` | `null` |
| `rpush` | `rpush($db, $key, $value, $expire = null)` | `null` |
| `lpop` | `lpop($db, $key)` | `null` |
| `rpop` | `rpop($db, $key)` | `null` |
| `llen` | `llen($db, $key)` | `0` |

### 집합

| 메서드 | 시그니처 | 기본값 |
|--------|-----------|---------|
| `sadd` | `sadd($db, $key, $member, $expire = null)` | `null` |
| `srem` | `srem($db, $key, $member)` | `null` |
| `smembers` | `smembers($db, $key)` | `[]` |
| `scard` | `scard($db, $key)` | `0` |
| `sismember` | `sismember($db, $key, $member)` | `false` |
| `sinter` | `sinter($db, $keys)` | `[]` |
| `sunion` | `sunion($db, $keys)` | `[]` |
| `sdiff` | `sdiff($db, $keys)` | `[]` |

`$expire` 인수를 받는 쓰기 메서드는 쓰기가 끝난 뒤 키 전체에 `EXPIRE $expire` 명령을 실행합니다.

***

©️ 2024 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
