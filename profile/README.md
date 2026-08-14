# UPTEC · 업텍

전력계통 R&D — PSS/E 자동화 · MMC-HVDC 시뮬레이션 · HIL/PHIL 테스트 인프라 · 실시간 시뮬레이션 플랫폼

## 처음 오셨다면

1. **[개발·협업 규칙](https://github.com/UPTEC-KOREA/.github/blob/main/RULES.md)** 을 먼저 읽는다 — 이 문서 하나로 일하는 방식을 파악할 수 있다
2. 공용 Claude 스킬셋을 설치한다 (30초):
   ```
   /plugin marketplace add UPTEC-KOREA/tta
   /plugin install uptec-core@uptec
   ```
3. 과제 담당자는 `uptec-rnd`도 설치한다

## 주요 저장소

| 저장소 | 내용 |
|---|---|
| [tta](https://github.com/UPTEC-KOREA/tta) | TTA 전사 실행 체계 설계 + 공용 Claude 스킬셋 마켓플레이스 |
| [.github](https://github.com/UPTEC-KOREA/.github) | 조직 규칙 · 전사 공통 템플릿 (이 저장소) |

## 세 가지만 기억하기

- **회사 저장소는 UPTEC-KOREA 소유로만** — 개인 계정에 만들지 않는다
- **`main`에 직접 push 금지** — PR + 리뷰 1인
- **시크릿(`.env`, 키 파일)은 절대 커밋 금지** — [RULES §5](https://github.com/UPTEC-KOREA/.github/blob/main/RULES.md#5-보안)
