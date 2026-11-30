# 인수인계 — BowlingGame (Unity VR 볼링) (2026-11-30 작성)

> 교육기관 계정 만료에 대비해 작성한 인수인계 문서입니다. 상세 지침은 `CLAUDE.md`와 `AGENTS.md`, 작업 상태는 `CHECKLIST.md`에 있습니다.

## 한 줄 요약
VR 볼링 게임입니다. 솔로 10프레임 게임, 플레이어 대 CPU 대전(레인 분리), 튜토리얼 씬, 일시 정지(RESUME, RETRY, EXIT)를 지원합니다.

## 환경
- Unity **6000.6.0f1**, XR Interaction Toolkit
- GitHub: `https://github.com/SeoSuHyeon1213/BowlingGame`

## 지금 상태 (2026-11-30 기준)
- **로컬 `main`이 origin보다 1커밋 뒤처져 있습니다.** `git pull`을 먼저 하세요.
- **커밋하지 않은 수정 17개**(`BowlingScene.unity`, `TutorialScene.unity`, 폰트와 .meta 파일들)와 미추적 5개가 있습니다.
  - `Assets/_Recovery/`는 Unity가 크래시 후 만든 복구 씬입니다. 필요 없는지 확인하고 지우세요.
  - `build 1_BackUpThisFolder_ButDontShipItWithYourGame/`과 `build 1.apk`는 빌드 산출물이라 커밋하지 않습니다.
- **stash 2개**가 있습니다. `git stash list`로 확인하세요.
- 로컬 전용 백업 브랜치 `backup/pre-remote-merge-20261117`이 있습니다(원격 병합 전 백업).
- 마지막 요청: "testone 브랜치에서 가져올 것이 있는지 확인"(결론은 정리되지 않음)

## 다음 할 일 (CHECKLIST.md)
- [ ] 공 회수 장치: `Ball Return Point`를 만들고, `BowlingBall.returnPoint`와 `BallReturnZone`을 연결한 뒤 Play로 확인
- [ ] **`Floor` 태그가 `TagManager`에 정의되어 있지 않습니다.** 점수와 효과음 판정에 영향을 줄 수 있으니 사용자가 결정해야 합니다.
- [ ] testone 브랜치 비교 결론 내기
