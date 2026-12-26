# php-redis-cli - 아키텍처

최종 업데이트: 2026-12-26

> [README](./README.ko.md)로 돌아가기

## 개요

```mermaid
graph TB
    A[호출자] --> B[pardnchiu\RDB]
    ENV[REDIS_HOST / PORT / PASSWORD] --> C[getConnection]
    B --> C
    C --> X[exec]
    X -->|연결됨| D[select db + 명령]
    X -->|연결 안 됨| E[안전한 기본값]
    D --> F[(Redis)]
    EXT[ext-redis \Redis] --> C
```

## Module: RDB

`pardnchiu\RDB`의 모든 공개 메서드는 `exec()` 메서드를 거칩니다. 이 메서드가 연결을 확보하고 데이터베이스를 전환합니다.

```mermaid
graph TB
    subgraph RDB
        CT[__construct] --> GC[getConnection]
        GC -->|client 있음| SKIP[건너뛰기]
        GC --> PC[pconnect host port 2.5s]
        PC -->|실패| LOG[error_log + client = null]
        PC --> AUTH{비밀번호 있음?}
        AUTH -->|예| AU[auth]
        AU -->|실패| LOG
        AUTH --> S0[select 0]
        EX[exec db callback default] --> GC
        EX -->|client 있음| SEL[select db + callback]
        EX -->|client가 null| DEF[기본값 반환]
        OPS[문자열 / 해시 / 리스트 / 집합 메서드] --> EX
        TTL[expire가 있는 쓰기] --> EXPIRE[expire key]
        DS[__destruct] --> CL[close]
    end
```

## 데이터 흐름

```mermaid
sequenceDiagram
    participant 호출자
    participant RDB
    participant Redis
    호출자->>RDB: set(1, key, value, 600)
    RDB->>RDB: getConnection()
    alt client가 null
        RDB->>Redis: pconnect + auth + select 0
        Redis-->>RDB: 성공 / 실패
    end
    alt 연결됨
        RDB->>Redis: SELECT 1
        RDB->>Redis: SET key value
        RDB->>Redis: EXPIRE key 600
        Redis-->>RDB: OK
        RDB-->>호출자: true
    else 연결 안 됨
        RDB-->>호출자: false
    end
```

## 상태 머신

```mermaid
stateDiagram-v2
    [*] --> 미연결
    미연결 --> 연결됨: getConnection 성공
    미연결 --> 미연결: 연결 / 인증 실패(error_log)
    연결됨 --> 연결됨: exec가 명령 실행
    연결됨 --> [*]: __destruct close
    미연결 --> [*]: __destruct
```

***

©️ 2024 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
