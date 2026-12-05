# 02. 시스템·기술 구조

## 배포와 모듈

```mermaid
flowchart TB
    P["스마트폰 LTE/5G · PC"] --> H["HTTPS · 관리형 앱 호스팅"]
    H --> A["Django 앱"]
    A --> D[("관리형 PostgreSQL")]
    A --> F["비공개 객체 저장소"]
    J["예약 실행 작업 처리기"] --> D
    J --> F
    D --> B["복구·별도 백업"]
```

앱·DB는 같은 Render 지역의 사설 연결 우선. 싱가포르 후보이며 국내 저장 조건·실제 응답·비용 확인 후 결정. DB 외부 접근은 차단 또는 운영 필요 시 제한한다. 객체 저장소 공급자는 미정. 임시 앱 파일시스템에 영구 보고·증빙을 보관하지 않는다.

|모듈|책임|
|---|---|
|accounts|개인 인증·행동 권한·계정 활성|
|catalog|제품·용기·LOT·설비|
|production|하루 합계·수정 차이·확정|
|exports|할당·이월·부족 승인·완료|
|inventory|변동 명세·잔액·예외|
|closing|정상 실사·대사·검증·마감|
|corrections|영향 미리보기·승인·버전|
|reports|마감 버전 스냅샷·이미지|
|operations|멱등 요청·감사·후속 작업|

업무 명령은 서비스 계층에서 수행한다. view/form/admin은 같은 서비스를 호출하며 DB를 우회 수정하지 않는다. ORM migration으로 스키마 변경을 관리한다. Django admin은 직원용 업무 화면을 대체하지 않는다.

## 기술 기준

Python·Django의 지원 중 안정 버전, PostgreSQL, Django template·CSS·필요 JavaScript, WSGI/ASGI 운영 서버. 패키지 버전과 잠금 파일은 구현 시 확정. Django 내장 인증은 기본이며 로그인 시도 제한·행동별 권한·감사·업무 버전은 별도 구현한다.

Render 유료 Web Service + 유료 Postgres를 기준으로 검토한다. 무료 플랜을 운영 백업 보장으로 가정하지 않는다. 사용량·저장·작업 실행·파일·세금·도메인 포함 비용표는 미완료이며 US$7 앱 최소요금 같은 과거 조회값을 총비용으로 제시하지 않는다.

## 보안·운영 경계

HTTPS, Secure/HttpOnly 세션 쿠키, CSRF, 허용 호스트, 비밀정보 환경변수, 운영 DEBUG 비활성. 사용자·권한은 서버 세션에서 확인. 계정 비활성·권한 회수 즉시 서버 검사. 개인정보·비밀정보를 로그에 기록하지 않는다. 보고·증빙 다운로드도 권한 검사 또는 짧은 유효기간 URL 사용.

개발·테스트·운영의 DB·자격증명을 분리. 운영 데이터로 AI 코딩 실험을 하지 않는다. 운영자·GitHub·호스팅 계정 접근은 앱 역할과 별도이며 MFA·최소권한 적용 제안.

## 공식 참고

- [Django 인증](https://docs.djangoproject.com/en/5.2/topics/auth/)
- [Django 트랜잭션](https://docs.djangoproject.com/en/5.2/topics/db/transactions/)
- [Render Django 배포](https://render.com/docs/deploy-django)
- [Render 지역](https://render.com/docs/regions)
- [요금](https://render.com/pricing)

링크의5.2는 대화 중 검토 문서 버전이며 구현 버전을 고정하지 않는다.
