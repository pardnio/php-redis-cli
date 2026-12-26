최종 업데이트: 2026-12-26

> [!NOTE]
> 이 README는 [SKILL](https://github.com/agenvoy/skill-readme-generate)로 생성되었습니다.

> [!WARNING]
> **2026-10-30에 보관 처리되었습니다.** php-redis-cli는 더 이상 유지보수되지 않으며 최종 릴리스는 `v1.0.0`입니다. `composer require pardnchiu/redis-cli` 명령은 계속 사용할 수 있지만 새 기능, 버그 수정, 보안 업데이트는 배포되지 않고 issue와 pull request도 더 이상 받지 않습니다.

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
<a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <a href="./README.ja.md">日本語</a> · <strong>한국어</strong> · <a href="https://php-redis-cli.pardn.io/ko/">문서</a>
</p>

***

> 호출별 데이터베이스 선택, 쓰기 시 만료 시간, 접속 불가 시 안전한 기본값을 갖춘 PHP Redis 클라이언트

## 목차

- [기능](#기능)
- [아키텍처](#아키텍처)
- [라이선스](#라이선스)
- [Author](#author)

## 기능

> `composer require pardnchiu/redis-cli` · [전체 문서](./doc.ko.md)

- **연결에 실패해도 멈추지 않음** — 연결과 로그인 실패는 error_log에만 기록되고, 모든 메서드가 false, 빈 배열, 0 같은 안전한 기본값을 반환하므로 호출하는 쪽에서 대체 처리를 할 수 있습니다.
- **자동 재연결** — 연결에 실패한 뒤에는 호출할 때마다 다시 시도하므로, 오래 실행되는 스크립트도 Redis가 돌아오면 복구됩니다.
- **호출별 데이터베이스 선택** — 모든 메서드의 첫 번째 인수가 DB 번호이므로 인스턴스 하나로 여러 논리 데이터베이스를 다룰 수 있습니다.
- **쓰기와 동시에 TTL 설정** — 문자열, 해시, 리스트, 집합의 쓰기 메서드가 만료 시간(초)을 받으므로 EXPIRE를 따로 호출할 필요가 없습니다.
- **자주 쓰는 데이터 타입 지원** — 문자열, 카운터, 해시, 리스트, 집합 연산, 일괄 읽기와 쓰기를 일관된 메서드 형식으로 제공합니다.

## 아키텍처

> [전체 아키텍처](./architecture.ko.md)

```mermaid
graph TB
    A[호출자] --> B[pardnchiu\RDB]
    ENV[REDIS_HOST / PORT / PASSWORD] --> C[getConnection]
    B --> C
    C -->|성공| D[exec: select db + 명령]
    C -->|실패| E[안전한 기본값]
    D --> F[(Redis)]
```

## 라이선스

이 프로젝트는 [MIT LICENSE](../LICENSE)로 배포됩니다.

## Author

Just [open an issue](https://github.com/pardnio/php-redis-cli/issues/new) to share an idea.

<a href="https://github.com/pardnio/php-redis-cli/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=pardnio/php-redis-cli&cache_bust=2026-12-26" alt="php-redis-cli contributors" />
</a>

***

©️ 2024 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
