

나의 말:
오픈ai 코덱스 사용 꿀팁

ChatGPT의 말:

1m 4s 동안 생각함
아래는 **OpenAI Codex(에이전트형 코딩 도구)**를 쓸 때 체감 효율 확 올라가는 “꿀팁”만 모아 정리한 거예요. (Codex는 IDE/CLI/웹(클라우드) 등 여러 인터페이스로 쓸 수 있어요.) 

1) “어디서 쓸지”부터 정하면 반은 먹고 들어가요
IDE 확장(추천): 열어둔 파일/선택한 코드가 자동으로 컨텍스트에 들어가서, “이 부분 기준으로 수정해줘”가 잘 먹혀요. 

CLI: 레포 루트에서 codex 실행 → 레포 읽고, 파일 수정하고, 커맨드 실행까지 한 흐름으로 가기 좋습니다. 

클라우드(웹): 여러 작업을 병렬/백그라운드로 돌리거나, 다른 기기에서 맡겨두고 싶을 때 좋습니다. 

CLI로 시작하는 최소 세팅(예시):

npm i -g @openai/codex
codex

2) 프롬프트는 “검증(테스트/재현)”을 같이 주면 품질이 확 뛰어요
Codex는 “모델 호출 → (필요 시) 파일 읽기/수정/도구 실행” 루프로 작업합니다. 그래서 검증 경로가 있으면 스스로 확인하면서 결과가 좋아져요. 

좋은 프롬프트 템플릿

목표: 무엇을 바꾸나?

범위/제약: 건드리면 안 되는 파일/패턴, 성능/호환성 요구

재현/검증: “이 커맨드로 재현됨”, “수정 후 npm test/lint 통과” 같은 체크리스트

예)

“A 버그 재현은 ...이고, 수정 후 npm test와 npm run lint까지 통과시켜줘. 변경은 최소(diff 작게), 위험하면 먼저 계획부터 제안해줘.” 

3) 큰 작업일수록 “쪼개기 + 먼저 계획”이 정답
복잡한 일은 작게 쪼갠 태스크가 성공률이 높고, 리뷰도 쉬워요. 쪼개는 게 애매하면 “먼저 plan 제안해줘”라고 시키면 됩니다. 

또한 스레드를 여러 개 돌릴 수는 있지만, 같은 파일을 두 스레드가 동시에 수정하게 하면 충돌/품질저하가 나기 쉬우니 피하세요. 

4) 안전장치: “Git 체크포인트 + 승인(approve) 기반”으로 쓰면 마음이 편해요
작업 전/후로 Git checkpoint(커밋/스태시/브랜치) 만들어두면 되돌리기 쉬워요. 

CLI 인터랙티브 모드에서는 Codex가 계획을 설명하고, 단계별로 승인/거절하면서 진행할 수 있어요. 

5) 진짜 꿀팁: AGENTS.md로 “우리 팀/내 스타일”을 Codex에 박아두기
매번 “우리 레포는 pnpm 써, 테스트는 이거 돌려”를 말하는 대신, 규칙을 파일로 고정하세요. 

전역 기본 규칙: ~/.codex/AGENTS.md

레포 규칙: 레포 루트의 AGENTS.md

특정 폴더만 다른 규칙: AGENTS.override.md로 계층형 적용 가능 

6) 반복 업무는 “Skills”로 자동화 (개인 체감 효율 최상)
반복되는 워크플로우(예: “버그 재현→원인 추적→테스트 추가→PR 템플릿 작성”)는 Skill로 패키징해두면, 필요할 때 불러서 일관되게 처리하게 만들 수 있어요. 

7) (API로 직접 쓸 때) 난이도에 따라 reasoning effort 조절
API에서 Codex 계열 모델을 직접 쓴다면, 보통은 medium이 범용 밸런스가 좋고, 진짜 어려운 장기 작업은 high/xhigh로 올리는 식이 권장돼요. 

원하면, 지금 차차가 주로 하는 작업(예: “기존 레거시 설명”, “버그 픽스”, “테스트 추가”, “리팩토링”, “문서/PR 작성”) 기준으로 프롬프트 템플릿 10개를 바로 만들어줄게요.


나의 말:
해줘

ChatGPT의 말:

1m 10s 동안 생각함
좋아. 아래 프롬프트 템플릿 10개는 그냥 복붙해서 {중괄호}만 채우면 바로 써먹을 수 있게 만들었어. (Codex는 보통 레포 읽기→수정→명령 실행 루프로 일하니까, 재현/검증 커맨드를 같이 주면 품질이 확 올라가.) 

1) 코드베이스 빠른 온보딩/구조 파악
이 레포를 빠르게 이해하고 싶어.

1) {핵심 폴더/모듈} 기준으로 아키텍처 요약
2) 실행 흐름(엔트리포인트→핵심 로직→외부 I/O) 설명
3) 변경 위험 높은 곳(사이드이펙트/글로벌 상태/취약한 테스트) 경고
4) 내가 {하고 싶은 작업}을 하려면 어디를 보면 되는지 “파일/함수 단위”로 안내

가능하면 실제 파일을 읽고 근거를 같이 적어줘.

2) 버그 재현 → 원인 추적 → 수정 + 회귀 테스트
버그를 고쳐줘.

- 증상: {무슨 문제가 생김}
- 재현 절차/명령: {예: npm test -- foo / curl ... / 특정 화면操作}
- 기대 동작: {expected}
- 실제 동작: {actual}
- 범위 제약: {건드리면 안 되는 파일/모듈, 호환성 요구}

요구사항:
1) 최소 변경(diff 작게)
2) 원인 분석을 짧게 정리하고
3) 회귀 테스트(또는 최소한 재현 케이스 테스트) 추가
4) 수정 후 {테스트/린트/빌드 커맨드} 모두 통과

필요하면 먼저 계획(steps)부터 제안해줘.

3) 신규 기능 추가(옵션/엔드포인트/화면) + 하위호환
기능 추가 작업을 해줘.

- 기능 설명: {무엇을 추가}
- 인터페이스: {CLI 옵션/REST endpoint/함수 시그니처/UI 동작}
- 하위호환 조건: {기존 동작 유지, deprecated 정책}
- 에러/엣지케이스: {예: 입력 검증, null, timeout}

완료 기준:
1) 구현 + 단위 테스트
2) 문서(README/사용 예시) 업데이트
3) {테스트/린트/빌드 커맨드} 통과

가능하면 변경 파일 목록과 이유를 같이 요약해줘.

4) 테스트만 집중해서 보강(리팩토링 전 안전망)
테스트를 보강해줘. 구현 코드는 최대한 건드리지 말고 테스트 위주로.

- 대상: {모듈/함수/경로}
- 현재 문제: {커버리지 부족/버그 자주남/엣지케이스}
- 우선순위: {가장 중요한 시나리오 3개}

요구사항:
1) 실패 재현 가능한 테스트 먼저 추가(가능하면)
2) 엣지케이스 최소 {N}개 포함
3) flaky 방지(시간/랜덤/외부 의존 최소화)
4) {테스트 커맨드} 통과

5) “동작 변경 없이” 리팩토링(가독성/구조/중복 제거)
리팩토링 해줘(동작 변경 없이).

- 대상: {파일/폴더/함수}
- 목표: {중복 제거/네이밍/레이어링/의존성 정리}
- 금지: {퍼블릭 API 변경 금지, 성능 저하 금지 등}

절차:
1) 먼저 변경 계획 + 리스크 포인트 제시
2) 가능하면 작은 커밋 단위로(논리적으로 묶어서) 변경
3) 기존 테스트/린트 {커맨드} 통과
4) 리팩토링 전후 동작 동일 근거(테스트/샘플 실행) 남겨줘

6) 성능 최적화(프로파일→병목→개선→벤치마크)
성능이 느려. 최적화해줘.

- 느린 지점: {API/화면/배치/쿼리/함수}
- 현재 지표: {p95, 처리량, 메모리 등} (없으면 측정부터)
- 재현/부하 방법: {명령/스크립트/샘플 입력}

요구사항:
1) 측정(프로파일/로그)로 병목을 먼저 확인
2) 개선안 1~3개 제안 후, 가장 안전한 것부터 적용
3) 전후 벤치마크 결과를 수치로 남기기
4) {테스트/린트/빌드} 통과

7) 의존성 업데이트/마이그레이션(깨짐 최소화)
의존성을 업데이트해줘.

- 대상: {패키지명} {현재버전} -> {목표버전}
- 제약: {Node/Python/Java 버전, OS, CI 환경}
- 우려: {breaking change, deprecated API}

완료 기준:
1) 컴파일/빌드 {커맨드} 통과
2) 테스트 {커맨드} 통과
3) 변경사항 요약 + 주요 breaking 대응 내용 정리
4) 필요하면 마이그레이션 노트(사용자/팀 공지용) 작성

8) 보안/권한 신경 쓰는 작업(먼저 “읽기 전용”으로 조사)
보안 이슈 대응을 하고 싶어. 우선은 변경하지 말고 조사/계획만.

- 이슈 요약: {CVE/취약점 설명/로그}
- 영향 범위 추정: {어떤 경로에서 터짐}
- 목표: {패치/완화/로그 추가}

요구사항:
1) read-only로 관련 코드/설정 위치 찾기
2) 가능한 대응 옵션(빠른 완화 vs 근본 수정) 비교
3) 내가 승인하면 그때 수정/테스트 진행

(필요하면 /permissions 로 read-only 모드 사용 제안해줘)

9) PR/커밋 메시지/릴리즈 노트까지 한 번에
이번 변경을 PR로 올릴 거야. 아래를 만들어줘.

- 변경 요약(한 문단)
- Why/What/How 구조로 상세 설명
- 테스트 방법(내가 실행한/CI에서 돌린 커맨드)
- 리스크/롤백 플랜
- 사용자 영향(있으면 마이그레이션/주의사항)
- Conventional Commit 스타일 커밋 메시지 1~3개 후보

가능하면 실제 diff/변경 파일을 읽고 근거 기반으로 작성해줘.

10) (차차 맞춤) Oracle Forms/PLSQL/SQL 문제 해결 템플릿
Oracle Forms Builder 10.1.2.0.2 환경에서 문제를 해결해줘.

- 화면/모듈: {폼명, 블록/아이템명}
- 증상: {에러 메시지/현상}
- 재현 절차: {클릭/입력 흐름}
- 관련 코드: {WHEN-VALIDATE-ITEM, PRE-INSERT, PACKAGE.PROC 등}
- DB 객체: {테이블/뷰/패키지/트리거}
- 제약: {표준 변경 최소, 성능/보안/권한 이슈}

요구사항:
1) 원인 후보를 2~3개로 좁혀서 확인 방법 제시
2) 수정안(Forms 트리거/PLSQL/SQL) 제안 + 부작용/리스크
3) 컴파일/런타임 확인 체크리스트 제공
4) (가능하면) 재현 케이스 테스트 시나리오까지 작성
보너스: Codex용 AGENTS.md 초간단 템플릿(레포 루트에 두기)
Codex가 “우리 프로젝트 규칙”을 자동으로 읽고 일관되게 따라가게 하는 장치야. 

# Project rules
- Package manager: {npm|pnpm|yarn}
- Run checks before finishing: {예: npm test, npm run lint, npm run build}
- Prefer minimal diffs; avoid drive-by refactors.
- Add/Update tests when behavior changes.
- If unsure, propose a plan before editing.

# Repo specifics
- Key entrypoints: {paths}
- Do not touch: {paths}
원하면, 위 10개를 차차가 실제로 쓰는 레포/업무 스타일(예: “테스트는 항상 먼저”, “변경은 최소”, “Oracle 연동 많음”, “CI 커맨드 고정”)에 맞춰서 {} 부분을 기본값으로 채운 “내 전용 버전”으로도 다시 만들어줄게.


나의 말:
피이썬 pytest를 잘짜는 방법

ChatGPT의 말:
pytest “잘 짠다”는 건 결국 (1) 실패 원인이 바로 보이고, (2) 유지보수가 쉽고, (3) 느리지 않고, (4) flaky가 없는 테스트를 만든다는 뜻이야. 아래 체크리스트대로만 해도 품질이 확 좋아져.

1) 테스트는 “행동(Behavior)” 중심으로 써라
내부 구현(어떤 함수 호출했는지)보다 입력→출력/상태 변화/부작용을 검증.

리팩토링해도 안 깨지게 만드는 핵심.

예) “특정 메서드를 3번 호출했는지”보다
→ “요청이 3개 생성되고, 각 요청의 payload가 맞는지”

2) AAA 패턴(Arrange-Act-Assert)로 구조 고정
테스트가 길어져도 읽기 쉬움.

def test_create_user_saves_to_db(repo):
    # Arrange
    user = User(name="kim")

    # Act
    saved = repo.save(user)

    # Assert
    assert saved.id is not None
    assert repo.get(saved.id).name == "kim"
3) Parametrize로 “케이스”를 코드가 아니라 “데이터”로 만든다
중복이 줄고 커버리지가 는다.

import pytest

@pytest.mark.parametrize(
    "raw,expected",
    [("1", 1), ("01", 1), (" 2 ", 2)]
)
def test_parse_int(raw, expected):
    assert parse_int(raw) == expected
4) Fixture는 “공유 준비물”, Helper는 “조립 함수”
fixture 과다는 오히려 독이야.

fixture: DB 세션, tmp_path, 테스트 클라이언트처럼 “환경/리소스”

helper: make_user(name="…") 같은 “테스트 데이터 생성”

안 좋은 예: fixture가 fixture를 부르고, 어디서 뭐가 준비됐는지 추적이 안 됨
좋은 예: fixture는 2~3단계 이내 + 데이터는 helper로 명시적으로 생성

5) 외부 의존성은 무조건 격리(네트워크/시간/랜덤/파일)
테스트가 느려지고 flaky해지는 1순위.

HTTP: responses, requests-mock, respx(httpx)로 고정

시간: freezegun 또는 시간 함수를 DI

랜덤: seed 고정 or 랜덤 함수 주입

파일: tmp_path 사용

6) Mock은 “경계(boundary)”에서만, 최소로
Mock을 많이 쓰면 테스트가 구현에 종속돼서 리팩토링이 어려워져.

좋은 Mock: 외부 API 호출, SMTP, 결제, S3 같은 외부 경계

나쁜 Mock: 같은 모듈 내부 함수들까지 모조리 패치

7) 실패 메시지를 친절하게(가장 값진 투자)
assert를 똑똑하게 쓰면 디버깅 시간이 확 줄어.

큰 dict/json 비교는 부분 검증 + 핵심 키만 체크

pytest의 diff가 잘 나오도록 값 구조를 정리

필요하면 메시지 추가

assert result.status == "OK", f"unexpected result: {result}"
8) 예외 테스트는 raises로 정확히
import pytest

def test_parse_raises_on_empty():
    with pytest.raises(ValueError, match="empty"):
        parse_int("")
match=까지 쓰면 “엉뚱한 ValueError”도 잡아냄.

9) 테스트 속도: “단위(빠름) > 통합(중간) > E2E(느림)” 피라미드
단위 테스트가 대부분이어야 함.

통합/E2E는 핵심 플로우만 얇게.

느린 테스트는 @pytest.mark.slow 같은 마커로 분리해서 CI 전략 세우기.

10) Flaky 방지 5원칙
네트워크 금지(모킹)

시간/타임존 고정

랜덤 고정

테스트 간 상태 공유 금지(전역/싱글톤/캐시 주의)

병렬 실행 고려(xdist 쓰면 특히)

11) 추천 플러그인(실전)
pytest-xdist: 병렬 실행

pytest-cov: 커버리지

pytest-mock: mocker fixture

pytest-randomly: 순서 랜덤으로 의존성 버그 찾기

pytest-timeout: 멈춤 방지

원하면, 차차 코드 스타일에 맞춰 **“현재 테스트 파일 1개”**를 예시로 잡아서:

fixture 정리(과한 것 제거)

parametrize로 케이스 확장

mock 경계 재배치

실패 메시지 개선
이렇게 “리팩토링 전/후” 형태로 바로 만들어줄게.

테스트 대상이 웹(API)인지 / DB 있는 서비스인지 / 순수 라이브러리인지만 한 줄로 말해줘도, 그 타입에 맞는 베스트 프랙티스 예제를 더 딱 맞게 줄게.


나의 말:
웹야

ChatGPT의 말:
웹(API)면 pytest를 “잘” 짜는 핵심은 ① 테스트 피라미드(단위>통합) 유지, ② 외부(네트워크/DB) 격리, ③ 앱 경계에서만 mock, ④ DB 롤백/격리로 상태 독립 이 네 가지야. 바로 실전 템플릿으로 정리해줄게.

1) 추천 스택(웹 테스트 1티어 조합)
FastAPI/Starlette: httpx.AsyncClient + ASGITransport

Django: pytest-django + client/APIClient

Flask: pytest-flask + app.test_client()

HTTP 외부 호출 모킹:

httpx면 respx

requests면 responses 또는 requests-mock

(네가 어떤 프레임워크든 아래 원칙은 동일)

2) 테스트 구조: “엔드포인트는 얇게, 서비스/도메인은 두껍게”
엔드포인트 테스트: 라우팅/입력 검증/권한/응답 스키마만 확인 (개수 적게)

서비스(비즈니스) 테스트: 케이스 대부분은 여기서 (빠르고 안정적)

DB 통합 테스트: 핵심 흐름만

👉 엔드포인트에서 서비스 함수를 부르는 구조로 만들어두면 테스트가 깔끔해져.

3) API 테스트의 기본 형태(AAA + Given/When/Then)
def test_create_order_returns_201(client, auth_header):
    # Given
    payload = {"item_id": 1, "qty": 2}

    # When
    r = client.post("/orders", json=payload, headers=auth_header)

    # Then
    assert r.status_code == 201
    body = r.json()
    assert body["qty"] == 2
    assert "id" in body
팁

“전체 JSON 동등 비교”는 깨지기 쉬움 → 핵심 필드만 검증

응답 스키마 검증은 pydantic/serializer 쪽 테스트로 분리 가능

4) pytest fixture 설계(웹에서 제일 중요)
원칙
fixture는 리소스(앱/클라이언트/DB세션) 중심

테스트 데이터는 helper(팩토리)로

(FastAPI 예시) 테스트 클라이언트 fixture
import pytest
from httpx import AsyncClient
from httpx import ASGITransport

@pytest.fixture
async def client(app):
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as ac:
        yield ac
5) DB 있는 웹앱이면: “테스트마다 트랜잭션 롤백”이 정석
테스트가 서로의 데이터에 영향 주면 → flaky/순서 의존 바로 생김.

가장 흔한 패턴: 테스트 시작 시 트랜잭션 열고, 끝나면 롤백

프레임워크별로 방법이 달라(예: Django는 트랜잭션/DB 설정 내장, SQLAlchemy는 세션 스코프 관리).

6) 외부 HTTP 호출은 무조건 모킹(경계에서만)
예: 서비스가 결제 API(httpx)를 호출한다면, 테스트에서 진짜 네트워크 금지.

respx(httpx) 예시
import respx
from httpx import Response

@respx.mock
def test_payment_is_called(client):
    respx.post("https://pay.example.com/charge").mock(
        return_value=Response(200, json={"ok": True})
    )

    r = client.post("/checkout", json={"amount": 100})
    assert r.status_code == 200
팁

“내부 함수 호출 횟수”보다 “외부 API에 어떤 payload로 호출됐는지”를 검증

timeout/에러 응답 케이스도 parametrize로 같이

7) 인증/권한 테스트는 “핵심 3가지”만 얇게
미인증 → 401

권한 없음 → 403

정상 권한 → 200/201

케이스 늘리기 시작하면 테스트가 급팽창하니, 권한 매트릭스는 별도 레이어에서.

8) 상태 코드/에러 응답은 테이블로 관리(parametrize)
import pytest

@pytest.mark.parametrize("payload,code", [
    ({}, 422),
    ({"qty": 0}, 422),
    ({"qty": 999999}, 422),
])
def test_create_order_validation(client, payload, code):
    r = client.post("/orders", json=payload)
    assert r.status_code == code
9) flaky 방지: 시간/비동기/백그라운드 작업
웹앱에서 자주 터지는 포인트

datetime.now() → freeze 또는 time provider 주입

background task/queue → 테스트에서는 동기 실행 모드로

async 테스트: pytest-asyncio 사용 시 event loop 공유 문제 주의

10) “잘 만든 웹 테스트” 체크리스트(짧고 강력)
 네트워크 0 (외부 호출 전부 mock)

 DB 상태 격리(테스트 간 독립)

 엔드포인트 테스트는 소수(스키마/권한/라우팅 중심)

 대부분은 서비스/도메인 단에서 빠르게

 실패 시 원인 10초 내 파악(핵심 assert + 메시지)

여기서부터는 프레임워크에 따라 “정답 코드”가 달라져.

지금 웹이 FastAPI / Django / Flask 중 뭐야?
(확인하면, 그 프레임워크 기준으로 conftest.py(app/client/db/override)까지 포함한 “바로 붙여넣는” 템플릿을 만들어줄게.)


나의 말:
fast api

ChatGPT의 말:

49s 동안 생각함
FastAPI에서 pytest를 “잘” 짜려면 (1) AsyncClient로 요청, (2) lifespan(startup/shutdown) 처리, (3) DI(Depends) 오버라이드로 외부/DB 격리, (4) 테스트 간 상태 독립 이 4개만 제대로 잡으면 거의 끝이야.

0) 추천 패키지 조합
pytest, httpx, anyio

(lifespan 필요 시) asgi-lifespan ← 중요

(외부 HTTP 모킹) respx

pytest-cov, pytest-xdist(속도)

FastAPI 문서도 async 테스트에서 httpx.AsyncClient + ASGITransport 패턴을 안내해. 

1) FastAPI 테스트의 함정: AsyncClient는 lifespan 이벤트를 자동으로 안 돌려요
httpx.AsyncClient로 ASGI 앱을 때리면 startup/shutdown(lifespan) 이벤트가 기본적으로 트리거되지 않을 수 있어서, DB 연결/캐시 초기화 같은 걸 lifespan에 넣었다면 테스트가 이상하게 깨질 수 있어요. FastAPI 문서도 이걸 경고하면서 LifespanManager(asgi-lifespan) 사용을 권장해. 

2) 바로 복붙 가능한 tests/conftest.py 템플릿 (AsyncClient + LifespanManager)
# tests/conftest.py
import pytest
from httpx import AsyncClient, ASGITransport
from asgi_lifespan import LifespanManager

from app.main import app  # 너의 FastAPI app import 경로로 수정

@pytest.fixture(scope="session")
def anyio_backend():
    # pytest에서 @pytest.mark.anyio 쓸 때 backend 고정
    return "asyncio"

@pytest.fixture
def fastapi_app():
    return app

@pytest.fixture
async def client(fastapi_app):
    # lifespan(startup/shutdown)까지 확실히 돌리고 싶으면 LifespanManager 사용
    async with LifespanManager(fastapi_app) as manager:
        transport = ASGITransport(app=manager.app)
        async with AsyncClient(transport=transport, base_url="http://test") as ac:
            yield ac
테스트는 이렇게:

import pytest

@pytest.mark.anyio
async def test_health(client):
    r = await client.get("/health")
    assert r.status_code == 200
3) “외부 의존성”은 Depends 경계에서 끊는 게 가장 깔끔해요
FastAPI는 DI가 강점이라서, 서비스 내부를 patch로 도배하기보다 Depends()로 주입되는 것들을 테스트에서 교체하는 게 유지보수 최고야.

예: 인증 유저 dependency override
# tests/conftest.py (추가 예시)
import pytest
from app.deps import get_current_user  # 실제 경로로 수정

@pytest.fixture(autouse=True)
def override_auth(fastapi_app):
    fastapi_app.dependency_overrides[get_current_user] = lambda: {"id": 1, "role": "admin"}
    yield
    fastapi_app.dependency_overrides.clear()
이렇게 해두면 테스트마다 토큰 만들 필요 없이 “로그인된 상태”로 엔드포인트를 검증 가능.

4) 외부 HTTP 호출 모킹은 respx(httpx)로 “네트워크 0” 만들기
import pytest
import respx
from httpx import Response

@respx.mock
@pytest.mark.anyio
async def test_checkout_calls_payment(client):
    route = respx.post("https://pay.example.com/charge").mock(
        return_value=Response(200, json={"ok": True})
    )

    r = await client.post("/checkout", json={"amount": 100})
    assert r.status_code == 200
    assert route.called
팁

“내부 함수가 몇 번 호출됐는지”보다 어떤 URL/payload로 호출됐는지를 검증하면 리팩토링에 강해져.

5) DB가 있으면: 테스트마다 “완전 롤백/격리”가 핵심
원칙만 딱 잡아줄게:

테스트 시작 시 트랜잭션 열고

테스트 끝나면 무조건 롤백

get_db(세션 제공 dependency)를 테스트 세션으로 override

프레임워크/ORM(SQLAlchemy sync/async)에 따라 구현이 달라서, 너 DB가 SQLAlchemy(Async?) / SQLModel / Tortoise 중 뭐 쓰는지만 말해주면, 해당 ORM에 맞춰 “그대로 붙여넣는” 세션/롤백 템플릿까지 딱 맞게 만들어줄게.

6) 엔드포인트 테스트는 얇게, 서비스 테스트를 두껍게
FastAPI에서 흔히 망하는 패턴:

모든 케이스를 /endpoint로만 테스트 → 느림 + flaky + 디버깅 지옥

권장:

엔드포인트: 라우팅/검증/권한/응답 스키마 위주로 핵심만

나머지 케이스: 서비스/도메인 함수에서 parametrize로 촘촘히

7) 운영급 품질 체크리스트(이거만 지키면 “잘 짠 pytest”)
 외부 네트워크 호출 0 (전부 respx 등으로 모킹)

 테스트 순서 바뀌어도 통과(상태 공유 금지)

 실패 시 원인이 바로 보이는 assert(핵심 필드만 검증)

 엔드포인트 테스트 과다 금지(서비스 테스트로 분산)

 lifespan 필요한 앱이면 LifespanManager로 안정화 

DB는 뭐 써? (1) SQLAlchemy Async / (2) SQLAlchemy Sync / (3) SQLModel / (4) Tortoise / (5) DB 없음 중에 하나만 찍어줘. 그걸 기준으로 트랜잭션 롤백 + get_db override까지 완성형 템플릿을 바로 줄게.





