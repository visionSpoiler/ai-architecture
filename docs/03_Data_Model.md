# 03. ERD·데이터 사전 초안

물리 migration·완전한 DDL이 아니다. 아래 필드와 제약을 구현 출발점으로 사용하고, 미결정 자료형·최대길이·인덱스는 구현 검토에서 확정한다.

## 공통

PK UUID, FK는 기본 RESTRICT/PROTECT. 이력 삭제 금지. created_at/updated_at은 timestamptz, 업무일 date, 표시는 Asia/Seoul. 수량 bigint, 농도 numeric(12,9) 제안(업무 정밀도 확인 전 고정 금지). 문자열 식별값은 앞자리0 보존; trim·정규화는 표시 원문과 별도 canonical 값 사용. version/revision은 단조 증가 정수. JSON 스냅샷은 보조 증빙이며 핵심 FK 대체 금지.

```mermaid
erDiagram
 PRODUCT ||--o{ PRODUCT_LOT : identifies
 EQUIPMENT ||--o{ PRODUCTION_RECORD : produces
 WORKDAY ||--o{ PRODUCTION_RECORD : records
 PRODUCT_LOT ||--o{ PRODUCTION_RECORD : targets
 EXPORT_ORDER ||--|{ EXPORT_ORDER_ITEM : contains
 PRODUCT_LOT ||--o{ EXPORT_ORDER_ITEM : specifies
 EXPORT_ORDER ||--o| EXPORT_COMPLETION : completes
 WORKDAY ||--o{ EXPORT_COMPLETION : attributes
 WORKDAY ||--o{ INVENTORY_TRANSACTION : records
 INVENTORY_TRANSACTION ||--|{ INVENTORY_ENTRY : contains
 PRODUCT_LOT ||--o{ INVENTORY_ENTRY : changes
 WORKDAY ||--o{ INVENTORY_COUNT : counts
 PRODUCT_LOT ||--o{ INVENTORY_COUNT : targets
 WORKDAY ||--o{ DAILY_CLOSING : versions
 DAILY_CLOSING ||--|{ CLOSING_LINE : snapshots
```

## 기준·업무

|테이블|주요 필드|DB/서비스 제약|
|---|---|---|
|container_type|id,name,canonical_name,is_active|canonical_name UNIQUE|
|product|id,chemical_name,canonical_name,container_type_id,concentration,is_active|물질 canonical·용기·농도 UNIQUE; 농도0~100|
|product_lot|id,product_id,lot_date|제품·LOT 날짜 UNIQUE|
|equipment|id,name,is_active|정규화 이름 UNIQUE|
|equipment_product|equipment_id,product_id|쌍 UNIQUE|
|workday|id,date,status,revision,previous_workday_id|date UNIQUE, 이전일 자기참조 금지; 단일 정상 열린 업무일 기본안|
|production_record|id,workday_id,equipment_id,product_lot_id,quantity,status,version|업무일·설비·LOT UNIQUE; quantity>0; DRAFT/APPLIED/CONFIRMED|
|production_revision|id,record_id,version,before,after,reason,actor_id,operation_id|record·version UNIQUE; 원본 보존|
|equipment_confirmation|id,workday_id,equipment_id,kind,confirmed_by,confirmed_at|업무일·설비 UNIQUE; PRODUCTION/NO_PRODUCTION|
|export_order|id,assigned_date,work_number,container_number,status,version|할당일·정규화 작업번호 UNIQUE; PENDING/LOADING/COMPLETED/CANCELLED|
|export_order_item|id,export_order_id,product_lot_id,quantity|quantity>0; 동일LOT 상세는 완료 때 합산|
|export_completion|id,export_order_id,workday_id,completed_by,completed_at,operation_id|order UNIQUE, 원본 완료 불변; 정정은 개정으로 표현|
|shortage_approval|id,order_id,plan_version,reason,requested_by,approved_by,status,confirmation_snapshot|조건 스냅샷·품목/수량·잔액 버전·승인시각 포함|

수출 상세는 최소1건을 서비스에서 강제. 날짜+컨테이너 UNIQUE는 보류하고 중복 경고. 작업번호/컨테이너 수정도 버전·감사 적용. 할당일은 완료일로 덮어쓰지 않는다.

## 재고·마감

|테이블|주요 필드|제약·의미|
|---|---|---|
|inventory_transaction|id,workday_id,kind,operation_id,actor_id,recorded_at|변동 원인·정정 연결|
|inventory_entry|id,transaction_id,product_lot_id,stock_state,delta|NORMAL/QUARANTINED, delta!=0|
|inventory_balance|workday_id,product_lot_id,stock_state,opening_quantity,movement_quantity,version,source_closing_id|업무일·LOT·상태 UNIQUE; 잠정=open+movement|
|inventory_exception|id,workday_id,product_lot_id,kind,stock_state,quantity,reason,related_exception_id|격리>0; 부분검사0 허용, 0은 변동 생성 없음|
|inventory_count_target|workday_id,product_lot_id,reason|정상 기초·변동 대상과 신규 발견 포함; 대상 누락 검사|
|inventory_count|id,workday_id,product_lot_id,quantity,version,counted_by,counted_at|정상만, 업무일·LOT UNIQUE, quantity>=0; 행 없음=미입력|
|count_revision|count_id,version,before,after,actor_id,reason|실사 수정 원본 보존|
|reconciliation|id,count_id,count_version,workday_revision,calculated_quantity,difference,reason,investigation_status|difference=count-calculated; 미해결 상태 허용, 사유·조사 기록|
|daily_closing|id,workday_id,version,source_revision,closed_by,closed_at,supersedes_id|업무일·version UNIQUE; 정정으로 새 버전|
|closing_line|closing_id,product_lot_id,stock_state,basis,opening_quantity,calculated_quantity,counted_quantity,difference,closing_quantity|마감·LOT·상태 UNIQUE; closing>=0|
|closing_export_snapshot|closing_id,completion_id,completion_revision,snapshot|당시 보고용 수출 내용 고정|

정상 closing_line은 basis=COUNTED, counted>=0, closing=counted, difference=counted-calculated. 격리는 basis=LEDGER, counted/difference=NULL, closing=calculated. 격리 잔량 초과 감소는 거부; 미등록 과거 사건 문제는 확인 대상으로 남긴다. 정상 잠정 음수는 가능하므로 모든 balance에 비음수 제약을 걸지 않는다.

초기 재고는 전용 initial_inventory_batch/line에 정상 독립 실사·격리 초기 장부 근거·확정자·시각 보존, 최초 초기화 한 번만 허용. 격리 초기 잔량 확인 방식은 O. 다음 업무일 opening은 최신 유효 마감의 해당 상태 closing을 참조하며 차이 재반영 금지.

## 제어·이력

|테이블|주요 필드|제약|
|---|---|---|
|operation|request_id,actor_id,command,target_id,payload_hash,status,result,committed_at|request_id UNIQUE, actor/명령/본문 일치 검사|
|correction_request|id,type,status,reason,requested_by,approved_by,version,impact_snapshot|자기 승인 표시, 원본 버전 연결|
|correction_change|request_id,대상별 FK,source_version,before,after|지원 대상별 typed FK와 정확히 하나 선택 CHECK|
|report|id,closing_id,status,file_key,checksum,generated_at|동일 출력 키 멱등, 원본·정정 구분|
|audit_log|id,actor_id,action,operation_id,before,after,reason,recorded_at|일반 앱 역할 UPDATE/DELETE 금지|
|outbox_job|id,type,dedupe_key,payload,status,attempts,next_run_at,lease_until,last_error|dedupe_key UNIQUE, 실패 재시도·lease 만료 재획득|

Django User/Group/Permission 활용, 계정 UUID는 초기 커스텀 User에서 결정. transaction 원인 FK는 생산개정/수출완료/예외/초기/정정별 typed link로 구현하고 원인 하나를 CHECK. 기존 단순 target_id는 operation 라우팅용이며 업무 FK를 대신하지 않는다.

인덱스 후보: export(status,assigned_date), completion(workday_id), entries(product_lot_id,transaction_id), transaction(workday_id), audit(recorded_at,actor_id), outbox(status,next_run_at). 조회계획·실측으로 조정.
