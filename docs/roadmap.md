# DeviceDiff 단계별 로드맵 및 실행 계획

> **연관 문서**: [README.md](../README.md)

---

## 1. 현재 진행 현황 (기획 · 데이터 모델링 단계)

- [x] 시장 현황 분석 및 서비스 컨셉·UX 확정 (하이브리드 탐색 + 통합 비교함 + 2D/직교 3D SVG)
- [x] 디자인 시스템 · URL 정규화 · SEO / 빌드 타임 OG 전략 설계
- [x] v1.0 기종 라인업 확정 (애플 19 · 삼성 22 · LG 5, 총 46종 및 파일럿 10종)
- [x] Cloudflare 1차 MVP + 리눅스 기반 관측성 · AWS 2차 비교 실습 인프라 상세 설계
- [x] 기기 JSON Schema · 자동 검증(`validate`) · 승인 해시(`approve`) · 조회용 SQLite 생성 스크립트 구축 및 46종 초안 수집
- [x] 비교 UI HTML 프로토타입 시안 제작
- [ ] 46종 원문 1:1 사람 검수 및 승인(`verified`)
- [ ] `Astro + React + Tailwind` 웹앱 스캐폴딩 및 구현

---

## 2. 향후 실행 계획 (6~8주)

### Phase 1 — 웹앱 MVP & `dev` 배포 파이프라인 구축 (2~3주)
- `Astro + React + Tailwind` 모노레포 구성, 2D/직교 3D 비교 캔버스·키보드 무게 토글·세부 옵션 선택 구현
- Terraform(`dev`/`prod`) + Wrangler 분리 세팅, GitHub Actions CI 검증 및 빌드 타임 OG 파이프라인 구축
- `dev` 환경 배포 및 스모크 테스트·롤백 흐름 검증

### Phase 2 — 데이터 검수 완성 · `v1.0` 공개 배포 · `v1.1` 확장 (2주)
- 46종 전 기종 `verified` 승인 완료 및 `validate:publish` 통과 후 `v1.0` 프로덕션 공개 배포
- 해설(3~5문장)이 포함된 대표 비교 20~30쌍 `sitemap.xml` 및 검색엔진(Google · Naver) 등록
- 최근 3년(2024~2026) 라인업(`v1.1`, 약 85~115종) PR 단위 순차 확장

### Phase 3 — 인프라 고도화 & 수익화 연동 (2~3주)
- 리눅스 기반 관측성 스택(Prometheus · Grafana · Alertmanager · Blackbox · Cloudflare GraphQL Exporter) 및 외부 Heartbeat 연동
- `dev` 격리 k6 부하테스트 · 국내 3사(KT/SKB/LGU+) 경로 및 TTFB 실측 · D1 백업/복구 리허설
- 소규모 AWS(VPC · ALB · ECS Fargate · IAM · GitHub OIDC) 비교 실습 및 비용·운영 리포트 작성 후 철거(`destroy`)
- ADR · SLO · Runbook · 장애 회고 문서화 및 저자극 제휴 링크(상단 + 버튼 인접 고지, `rel="sponsored"`) 연동
