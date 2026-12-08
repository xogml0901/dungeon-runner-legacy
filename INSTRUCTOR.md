# 교수자 안내 (배포 전 이 파일은 제거)

## 1. 심어 둔 스멜 지도 (9주차 실습 A와 동일 체계)
| 위치 | 스멜 | 10주차 처방 | 검증 테스트 |
|---|---|---|---|
| RewardSystem.Proc 시그니처 | 나쁜 이름(Proc) + 긴 매개변수(5개) | Rename → `ApplyStageReward` (매개변수 객체화는 심화) | 전체 |
| `c * 10 + b * 50`, `1.2f/1.5f`, `60/90/120`, `999999` | 매직 넘버 | 상수화(표준) / 테이블화 논의(심화) | 제공1·TODO2·3·5 |
| 주석 구획(보상 계산/등급 판정/기록) | 긴 메서드 | Extract Method ×3 | 전체(초록 유지) |
| Wallet.GrantStageReward / GrantShopRefund | 중복 코드(한도 로직) | 추출 후 호출 통합 | TODO5 |
| Proc 하단 주석 블록(oldR) | 죽은 코드 | 삭제(버전 관리가 이력 보존 — 11주차) | 없음(삭제 무위험) |
| CombatCalc.Damage 문자열 분기 | 타입 분기 | 전략 패턴 전환(심화 — 6주차 2.4) | TODO6 |
| public 필드(grade·gold) | 캡슐화 결여 | 논의용(수정은 선택) | — |

## 2. TODO 정답 (검산 완료)
TODO1: t=60 → 등급 "A", 보상 10 / TODO2: 60 / TODO3: 105 / TODO4: "C" / TODO5: 999,999 / TODO6: slime 4, boss 7

## 3. 정답 브랜치 구성안 (11주차 시연·채점 대조용)
`solution` 브랜치를 만들어 **커밋 단위 = 리팩토링 기법 단위**로 쌓아 두면 수업 시연 자료가 됩니다:
1. `refactor: Rename Proc -> ApplyStageReward` (IDE Rename — 테스트 초록 확인)
2. `refactor: Extract CalcBaseReward / JudgeGrade / Record` (Extract Method ×3)
3. `refactor: Replace magic numbers with named constants` (COIN_VALUE, BOSS_VALUE, GOLD_CAP…)
4. `refactor: Remove dead code (old formula comment)`
5. `refactor: Unify gold-cap logic in Wallet` (중복 통합)
6. (심화) `refactor: Replace type branch with Strategy in CombatCalc`
각 커밋 직후 `dotnet test` 초록 스크린샷을 커밋 메시지에 언급하게 하면 채점이 쉬워집니다.

## 4. GitHub Classroom 배포
1. 이 폴더를 GitHub 저장소로 푸시(INSTRUCTOR.md 제거) → 저장소 설정에서 **Template repository** 체크
2. Classroom 과제 생성 시 이 템플릿 지정 → 학생별 저장소 자동 생성
3. `.github/workflows/grade.yml`이 push마다 `dotnet test`를 실행 — Actions 탭의 초록/빨강이 1차 채점
4. 자동 채점 기준 제안: Passed ≥ 8 (제공 2 + TODO 6) & Failed = 0 → 실습 A 통과
5. 실습 B(리팩토링)는 수동 채점: 커밋 단위·기법명·초록 유지가 기준

## 5. 배포 전 확인 절차 (교수자 1회)
- [ ] Unity 2022.3에서 열기 → Test Runner EditMode에서 제공 2건 초록 확인
- [ ] 빈 씬 + DemoRunner 부착 → 재생 → 정산 버튼 동작 확인 (데모 씬은 그때 저장해 커밋해도 좋음)
- [ ] (선택) Unity 6에서 열어 업그레이드 승인 → 동일 동작 확인
- [ ] `dotnet test ci/Game.Core.Tests.csproj` 로컬 1회 (컨테이너 제약으로 이 명령의 실기동만 미검증 — 소스 컴파일과 12건 산술 검산은 완료됨)
