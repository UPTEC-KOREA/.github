# 기여 규칙 (전 저장소 공통)

이 파일은 UPTEC-KOREA의 모든 저장소에 기본 적용된다. 저장소별 CONTRIBUTING.md가 있으면 그쪽이 우선한다.
전체 규칙은 [RULES.md](https://github.com/UPTEC-KOREA/.github/blob/main/RULES.md).

## 브랜치

```
main (보호 — 직접 push 금지)
 └─ feature/<설명>  또는  fix/<설명>
```

## 커밋 메시지

`<유형>: <무엇을 왜>` — 한국어 허용

| 유형 | 용도 |
|---|---|
| `feat` | 기능 추가 |
| `fix` | 버그 수정 |
| `docs` | 문서 |
| `skill` | 공용 스킬(`SKILL.md`) 변경 |
| `chore` | 설정·빌드·잡무 |

예: `skill: uptec-project-report에 RM tax-invoices 폴백 추가`

## PR

- 1명 이상 승인 후 merge
- 작게 쪼갠다 — 리뷰 불가능한 크기의 PR은 나눠 달라고 요청받는다
- 스킬 변경 PR은 `claude plugin validate .` 통과 + 버전 범프를 포함해야 한다

## 커밋 전 확인

- [ ] `.env`, 키 파일 등 시크릿이 포함되지 않았다
- [ ] 이 산출물의 자리가 Git이 맞다 (문서 협업 편집이면 Drive, 앱 데이터면 GCS — [RULES §2](https://github.com/UPTEC-KOREA/.github/blob/main/RULES.md#2-저장-위치--3분-체계))
