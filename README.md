# AI Architecture — CIMS

2026-12-05 KST · 문서 v0.1 · 설계 및 조건부 개발 인계

CIMS(Chemical Inventory Management System)의 소프트웨어 아키텍처 설계 저장소다. BA → PO/PM → UX/UI 산출물과 후속 사용자 확인을 연결한다. 실제 앱 구현, 배포, 성능·보안·복원 시험 및 현장 인수 완료를 의미하지 않는다.

## 문서 읽는 순서

1. [요구사항·변경 기준](docs/01_Baseline_Decisions.md)
2. [시스템·기술 구조](docs/02_System_Architecture.md)
3. [ERD·데이터 사전](docs/03_Data_Model.md)
4. [API·트랜잭션](docs/04_API_Transactions.md)
5. [권한·정정·보고](docs/05_Authorization_Corrections.md)
6. [운영·복구](docs/06_Operations_Recovery.md)
7. [개발 작업·인수·추적성](docs/07_Implementation_Acceptance.md)
8. [검증 기록·미확정 사항](docs/08_Validation_Open_Issues.md)

## 선행 자료

- [BA](https://github.com/visionSpoiler/ai-business-analyst): BRD·프로세스·SRS. 비공개 원문을 이 공개 저장소에 복제하지 않는다.
- [PO/PM](https://github.com/visionSpoiler/ai-product-manager): MVP·PRD·백로그·인계
- [UX/UI](https://github.com/visionSpoiler/ai-ux-ui-designer): 화면·프로토타입·QA·기술 인계

선행 기준 커밋: BA 9161e0c50b827d6e64a986d2117398fde98852e3 / PM 5fcf5d8b462381f359c6b2600e785a17198e463c / UX e3fa4aa867812f93287165148c821c38c5349399. 후속 사용자 확인은 문서01의 변경 이력을 참조한다.

## 상태와 사용 범위

사용자가 확인한 업무 사실·선택, 아키텍트 제안, 미확정 사항을 구분한다. 기술 버전·요금은 실제 도입 때 공식 자료로 재확인한다. 예시 수량은 가상이며 실제 사업장·고객·직원·작업번호·비밀정보는 포함하지 않는다.

## 재사용 아키텍트 스킬

- [software-architect SKILL.md](skills/software-architect/SKILL.md)
- [산출물 템플릿](skills/software-architect/references/templates.md)
- [검토 체크리스트](skills/software-architect/references/checklist.md)

스킬을 지원하는 도구의 스킬 디렉터리에 software-architect 폴더 전체를 복사한다. 자동 인식 경로는 도구마다 다르다. 일반 채팅에서는 SKILL.md와 필요한 프로젝트 자료를 제공한다.

예시 요청: “software-architect 스킬을 사용해 이 기획서의 실제 앱 아키텍처를 설계해 줘. 운영 조건과 위험한 처리 흐름을 먼저 검토하고, 데이터·API·권한·복구·개발 인계까지 연결해 줘.”

스킬은 프로젝트에 맞춰 구조를 선택하며 CIMS의 기술 스택이나 업무 규칙을 강제하지 않는다. 스킬 복사만으로 로컬 설치나 GitHub 쓰기·결제·배포 권한이 부여되지는 않는다.

검증: 필수 frontmatter·이름·상대 링크·코드펜스 기본 검사 통과. 번들 quick_validate.py는 PyYAML 미설치로 실행 실패했다. 실제 다른 프로젝트에서의 행동 검증은 미실시다.
