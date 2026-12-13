# AGENTS.md - 깐비의 취향 선반

이 레포는 갑양 vault `D:\2027_Git\gabi_plan_control`과 연결된 프로젝트다. Codex는 이 파일을 프로젝트 기준 문서로 사용한다.

## 프로젝트 정보

- 프로젝트: 깐비의 취향 선반
- GitHub: https://github.com/kkanbi/kkanbi-picks
- 로컬 경로: D:/2026_MyWorks/SNS/kkanbi-picks
- 목표: 직접 써본 추천템의 등급·장단점·구매 링크를 한곳에서 관리하는 프로필 페이지
- 연결된 vault: `D:\2027_Git\gabi_plan_control`

## 세션 시작 루틴

작업을 시작하기 전에 다음을 확인한다.

1. `D:\2027_Git\gabi_plan_control\_system\Memory.md`
2. `D:\2027_Git\gabi_plan_control\_system\Action_Tracker.md`
3. 이 레포의 `docs/CHANGELOG.md`
4. 이 레포의 `README.md`, `docs/ARCHITECTURE.md`, `docs/SETUP.md`

## 시행착오 즉시 기록

버그, 에러, 막힘을 해결한 직후에는 사용자가 요청하지 않아도 바로 이 레포의 `docs/CHANGELOG.md` 하단에 PROB 항목을 추가한다.

```text
### [PROB-XXX] 제목 (YYYY-MM-DD)
**문제 (Problem)**: 증상
**원인 (Cause)**: 근본 원인
**해결 방법 (Solution)**: 해결 단계
```

- 번호는 기존 마지막 PROB 번호 +1
- 각 항목은 1~3줄이면 충분하다.

## 기록 라우팅

| 기록 타입 | 저장 위치 |
|-----------|----------|
| 시행착오 | 이 레포 `docs/CHANGELOG.md` |
| 중요 결정 | `D:\2027_Git\gabi_plan_control\_system\Decision_Log.md` |
| 새 할 일 | `D:\2027_Git\gabi_plan_control\_system\Action_Tracker.md` |
| 세션 요약 | `D:\2027_Git\gabi_plan_control\70_Sessions\YYYY-MM-DD_kkanbi-picks.md` |
| 오늘 한 일 | `D:\2027_Git\gabi_plan_control\60_Journal\YYYY-MM\YYYY-MM-DD.md`의 `## 메모` |

## Codex 명령

- `/wrap`: 이번 세션 기록 정리
- `검수해줘`: 읽기 전용으로 화면·링크·상품 정보·접근성을 검수

## 문서 관리

- 코드 변경 시 `docs/CHANGELOG.md`를 갱신한다.
- 기능 추가/변경은 `Added` 또는 `Changed`에 남긴다.
- 버그 수정은 `Fixed`와 PROB 기록을 남긴다.
- 큰 구조 변경 전에는 `docs/ARCHITECTURE.md`를 먼저 확인한다.
