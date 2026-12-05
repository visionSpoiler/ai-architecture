# 04. API·트랜잭션 계약 초안

전체 OpenAPI·실행 서버가 아닌 주요 업무 계약이다. 모든 상태 변경은 서비스 계층에서 수행한다.

## 공통 계약

/api/v1 접두어, UUID 경로, JSON, 세션 인증·CSRF. 비활성 사용자 차단. 변경 요청 Idempotency-Key(UUID), expectedVersion, workdayId 사용. 최초 실사 expectedVersion=0. 서버 시각 UTC ISO8601, 업무일 YYYY-MM-DD. 사용자 ID·권한은 본문에서 받지 않는다.

성공 예:
```json
{"operationId":"uuid","status":"SUCCEEDED","entityId":"uuid","entityVersion":4,"workdayRevision":28,"committedAt":"2026-12-05T08:10:00Z"}
```

오류 예:
```json
{"code":"VERSION_CONFLICT","message":"기록이 변경되었습니다. 다시 확인해 주세요.","fieldErrors":{},"latestUrl":"/api/v1/exports/uuid"}
```

|HTTP|코드|동작|
|---|---|---|
|400|INVALID_REQUEST|형식 수정|
|401|AUTHENTICATION_REQUIRED|로그인 후 대상·결과 재조회|
|403|PERMISSION_DENIED|권한 안내|
|404|NOT_FOUND|대상 확인|
|409|VERSION_CONFLICT / INVALID_STATE / WORKDAY_CLOSED|재조회 또는 정정 경로|
|409|IDEMPOTENCY_KEY_REUSED|다른 본문 키 재사용 금지|
|422|VALIDATION_FAILED / APPROVAL_REQUIRED|필드 수정·승인 요청|
|503|TEMPORARILY_UNAVAILABLE|결과 조회, 동일 키 재시도|

## 엔드포인트 목록

|방법·경로|입력·응답·효과|
|---|---|
|GET /inventory|제품·LOT·상태 필터, 업무일·버전·기초·잠정·갱신시각 반환|
|GET /exports?status=pending|과거 이월+신규 목록, 페이지네이션|
|GET /exports/{id}|최신 계획·품목·버전·할당/완료일|
|POST /exports|할당일·작업번호·컨테이너·상세1개 이상, 재고 불변|
|PATCH /exports/{id}|expectedVersion·변경값·사유, 확인·승인 무효화|
|POST /exports/{id}/cancel|완료 전 허용 상태만; 완료 취소로 복원 금지|
|POST /exports/{id}/completion-preview|계획·재고 스냅샷, 부족·버전 토큰, 재고 불변|
|POST /exports/{id}/complete|workdayId·expectedVersion·confirmationToken·checks·shortageApprovalId|
|POST /exports/{id}/shortage-requests|적재 확인·부족 사유·계획/재고 토큰, 차감 없음|
|POST /shortage-requests/{id}/approve 또는 /reject|expectedVersion·판단 사유, 자기 승인 허용, 차감 없음|
|POST /production|업무일·설비·LOT·수량, 초안 생성|
|PATCH /production/{id}|초안 필드 수정, 버전·사유|
|POST /production/{id}/apply|workdayId·expectedVersion·quantity·reason, 차이 반영|
|POST /equipment/{id}/confirm-production|업무일·확인 종류, 초안/미반영·누락 검사|
|POST /inventory-exceptions|kind·LOT·state·quantity·reason, 유형별 변동|
|GET /workdays/{id}/count-targets|실사 대상·미입력 상태|
|PUT /workdays/{id}/counts/{lotId}|expectedVersion·quantity, 정상 독립 실사|
|POST /workdays/{id}/reconciliations|대상·실사버전·사유·조사상태|
|POST /workdays/{id}/closing-validation|통과/보완 목록·업무일 버전·검증토큰|
|POST /workdays/{id}/close|검증토큰, 스냅샷 확정|
|POST /workdays|date·previousClosingId, 이전 확정 검증·기초 한 번 승계|
|POST /corrections|type·원본/버전·변경안·사유|
|POST /corrections/{id}/preview 또는 /submit|영향 미리보기/검토 버전 제출|
|POST /corrections/{id}/approve 또는 /reject|최신 영향 확인, 승인·반영 원자 처리|
|POST /reports|closingId·출력 형식, 생성 작업 등록|
|GET /reports/{id}|생성상태·권한 있는 다운로드 경로|
|GET /operations/{requestId}|본인 또는 명시적 감사 권한만 결과 조회|

기준정보·계정 CRUD, 예외 정정 세부 필드·검색 정렬·페이지 크기 상한은 상세 구현 전 보완. 제품/LOT 교체·업무일 변경은 수량 수정 API와 별도 명령으로 구현. 현재 계약을 완전한 API 구현으로 보지 않는다.

## 멱등성 구현

operation 키는 actor·명령·대상·canonical payload hash에 결합한다. DB unique로 경쟁 요청 한 개만 실행. 성공 operation과 업무 효과를 같은 트랜잭션에 커밋한다. 미커밋 요청 조회는 UNKNOWN일 수 있어 미반영으로 단정 금지. durable PROCESSING을 별도 저장한다면 lease·실패 회수 설계와 테스트를 먼저 추가해야 한다.

본문이 같은 재전송은 기존 성공 결과 반환. DB 오류 전체 롤백 뒤 같은 키 재시도 허용. 업무 거절 결과를 영구 저장할지 정책 확정 필요; 수정된 입력은 새 키 사용. 성공 결과 조회 전 현재 권한 재검사. 키 보존기간은 O이며 수출완료 UNIQUE 같은 업무 제약은 키 정리 후에도 유지한다.

## 잠금·경쟁

기본 READ COMMITTED + select_for_update + 고유 제약을 출발점으로 한다. 관련 업무일을 날짜순, 수출/생산 기록을 UUID순, 잔액을 LOT·상태순으로 잠근다. 승인도 관련 업무일 잠금부터 획득. 모든 경로가 같은 규칙을 따른다. 사용자 대기·외부 통신·파일 생성은 잠금 밖이다. 교착/직렬화 실패는 제한된 내부 재시도, 최종 실패는 같은 키로 재시도 안내.

계획 변경도 열린 업무일 잠금 후 계획 잠금을 사용해 마감 보고 검토와 경쟁을 제어한다. 할당일은 감사 식별이며 과거 할당 계획이라는 이유로 과거 workday 일반 수정 권한을 얻지 않는다. 다음 작업일 개설은 이전·새 업무일 생성 경쟁을 advisory lock 또는 단일 사업장 제어행 잠금으로 보호(구현 선택 검증 필요).

### 수출 완료

권한·키 → 업무일/계획/잔액 잠금 → 상태·버전·실제 전량/LOT/라벨 확인 → 동일LOT 합산 → 최신 확인토큰·부족승인 검사 → 모든 변동·완료·감사·operation 저장 → commit. 다른 키로 이미 완료된 경우 추가 차감 없이 완료 정보 반환. 불일치 입력을 무시한 성공으로 꾸미지 않는다.

토큰은 서버가 저장하거나 서명하며 사용자·계획버전·대상 잔액 버전·업무일·기한에 결합. 무관한 재고 변경으로 모든 확인을 무효화하지 않되 관련 변경은 재확인. 승인 필요 시 완료 미반영. 실제 적재 확인시각과 DB 완료 확정시각 분리.

### 생산·실사·마감

생산 delta=새 반영량-직전 반영량, 초안 재고 영향0. 설비 확정 뒤 일반 수정 금지. 실사 target 전부 포함·미입력/0 구분, 신규 발견은 기준정보 권한과 연결.

마감 잠금 중 생산/수출실적/예외/정상실사/대사/관련 미해결 요청을 재검증. 미적재 대기 자체는 마감 차단 아님. 승인대기 중 실제 적재 완료 기록이 누락되면 정상 마감 차단. 클라이언트 타임아웃만 영구 차단 사유로 삼지 않고 서버 업무 상태를 조사한다. 계산 차이 자체는 차단 아님; 차이 사유·조사 상태 필요.

마감은 단일 트랜잭션으로 정상 COUNTED·격리 LEDGER·보고용 수출 스냅샷·감사·outbox 저장. 후속 작업은 lease·고유 dedupe_key로 중복 실행 제어. 정확히 한 번의 외부 실행을 가정하지 않고 멱등 파일 키·체크섬으로 재시도.

## 상태

수출 PENDING→LOADING(선택)→COMPLETED, PENDING→COMPLETED/CANCELLED. 일 종료 부분 적재 이월은 지원하지 않으며 예외 발견 시 현장 확인. 부족 승인 DRAFT/PENDING/APPROVED/REJECTED/INVALIDATED. 업무일 OPEN→CLOSED; 검증 성공은 revision에 묶인 토큰이지 영구 상태 아님. 정정으로 CLOSED를 OPEN으로 되돌리지 않는다.
