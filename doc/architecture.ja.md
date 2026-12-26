# php-redis-cli - アーキテクチャ

最終更新：2026-12-26

> [README](./README.ja.md) に戻る

## 概要

```mermaid
graph TB
    A[呼び出し元] --> B[pardnchiu\RDB]
    ENV[REDIS_HOST / PORT / PASSWORD] --> C[getConnection]
    B --> C
    C --> X[exec]
    X -->|接続あり| D[select db + コマンド]
    X -->|接続なし| E[安全な既定値]
    D --> F[(Redis)]
    EXT[ext-redis \Redis] --> C
```

## Module: RDB

`pardnchiu\RDB` のすべての公開メソッドは `exec()` を通ります。このメソッドが接続を確保し、データベースを切り替えます。

```mermaid
graph TB
    subgraph RDB
        CT[__construct] --> GC[getConnection]
        GC -->|client あり| SKIP[スキップ]
        GC --> PC[pconnect host port 2.5s]
        PC -->|失敗| LOG[error_log + client = null]
        PC --> AUTH{パスワードあり?}
        AUTH -->|はい| AU[auth]
        AU -->|失敗| LOG
        AUTH --> S0[select 0]
        EX[exec db callback default] --> GC
        EX -->|client あり| SEL[select db + callback]
        EX -->|client が null| DEF[既定値を返す]
        OPS[文字列 / ハッシュ / リスト / セットのメソッド] --> EX
        TTL[expire 付きの書き込み] --> EXPIRE[expire key]
        DS[__destruct] --> CL[close]
    end
```

## データの流れ

```mermaid
sequenceDiagram
    participant 呼び出し元
    participant RDB
    participant Redis
    呼び出し元->>RDB: set(1, key, value, 600)
    RDB->>RDB: getConnection()
    alt client が null
        RDB->>Redis: pconnect + auth + select 0
        Redis-->>RDB: 成功 / 失敗
    end
    alt 接続あり
        RDB->>Redis: SELECT 1
        RDB->>Redis: SET key value
        RDB->>Redis: EXPIRE key 600
        Redis-->>RDB: OK
        RDB-->>呼び出し元: true
    else 接続なし
        RDB-->>呼び出し元: false
    end
```

## 状態遷移図

```mermaid
stateDiagram-v2
    [*] --> 未接続
    未接続 --> 接続済み: getConnection 成功
    未接続 --> 未接続: 接続 / 認証に失敗（error_log）
    接続済み --> 接続済み: exec がコマンドを実行
    接続済み --> [*]: __destruct close
    未接続 --> [*]: __destruct
```

***

©️ 2024 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
