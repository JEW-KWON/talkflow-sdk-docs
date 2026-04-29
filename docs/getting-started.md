# Getting Started

> 처음 사용한다면 이 문서부터 읽으세요. 설치 → 인증 → 첫 연결까지 순서대로 안내합니다.

---

## 설치

### NPM

```bash
npm install @vibexnpm/talkflow
```

NPM 으로 설치하면 Firebase 도 자동 함께 설치됩니다 (푸시 알림용).

### CDN

```html
<!-- 최신 버전 (권장) -->
<script src="https://cdn.jsdelivr.net/npm/@vibexnpm/talkflow"></script>

<!-- 특정 버전 지정 -->
<script src="https://cdn.jsdelivr.net/npm/@vibexnpm/talkflow@1.0.0"></script>

<!-- 메이저 버전만 지정 (1.x.x 중 최신) -->
<script src="https://cdn.jsdelivr.net/npm/@vibexnpm/talkflow@1"></script>

<script>
    // jwtToken 은 고객사 backend 에서 미리 발급받아야 합니다.
    const client = new TalkFlowSDK.default({
        apiKey: 'CLIENT_KEY',
        projectId: 'your-project-id',
        jwtToken: '<고객사 backend 에서 받은 JWT>'
    });
</script>
```

> **참고**: 운영 환경에서는 특정 버전을 명시하는 것을 권장합니다.

CDN 사용 시 웹 푸시 활성화는 [docs/push.md](push.md#cdn-사용-시) 참고.

---

## API 사용 패턴

TalkFlow SDK는 **단일 `client` 인스턴스**로 모든 기능에 접근합니다. 메서드와 이벤트 모두 `client.xxx()` / `client.on(...)` 형태로 통일되어 있습니다.

```javascript
// ✅ 권장 — 모든 메서드는 client 에 직접 호출
const detail = await client.enterRoom(roomId);
await client.sendMessage(roomId, request);
const inCall = client.isInCall();

// ✅ 권장 — 모든 이벤트는 client 에 직접 구독
client.on('chatMessage', handler);
client.on('messageRead', handler);
client.on('callStarted', handler);
```

내부적으로 채팅 (ChatClient), WebRTC (WebRTCClient), 푸시 (PushManager) 서브 모듈로 구성되어 있지만 외부에서는 `client` 만 사용하면 됩니다. 내부 구조 변경에도 고객 앱 코드는 영향받지 않습니다.

---

## 인증 및 API Key

### API Key 종류

TalkFlow 는 프로젝트당 **두 종류의 API Key** 를 발급합니다. 접두사로 구분됩니다:

| 키 | 접두사 | 위치 | 용도 |
|---|---|---|---|
| **Server Key** | `sk-` | 고객사 backend 환경변수 | 전체 API 접근 (JWT 발급 포함) |
| **Client Key** | `ck-` | 브라우저 SDK | 채팅/통화/조회만 (JWT 발급 차단) |

Client Key (`ck-`) 는 브라우저에 노출되어도 안전합니다. JWT 없이는 인증 필요 API 를 호출할 수 없고, JWT 발급 엔드포인트 (`/api/v1/users/auth`) 는 `allowedEndpoints` 에서 제외되어 서버가 403 으로 차단합니다.

### 보안 정책

| 정책 | 설명 |
|---|---|
| **Client Key 로 JWT 발급 차단** | `ck-` 키로 `/api/v1/users/auth` 호출 시 서버 403 반환 |
| **Server Key 브라우저 사용 차단** | 프로덕션 환경에서 `sk-` 키로 브라우저 (Origin 헤더 감지) 에서 호출 시 서버 403 반환 |
| **SDK 경고** | `sk-` 키로 SDK 초기화 시 개발 환경은 `console.warn`, 비개발 환경은 `console.error` 출력 |

---

## 빠른 시작 (개발/프로토타입) — Server Key 사용

개발 환경에서는 Server Key 로 SDK 에서 직접 사용자 등록/연결이 가능합니다:

```javascript
import TalkFlowClient from '@vibexnpm/talkflow';

const client = new TalkFlowClient({
    apiKey: 'sk-xxxx',             // 개발용 Server Key
    projectId: 'your-project-id',
    env: 'development'             // ← 개발 모드 (sk- 허용)
});

// 사용자 등록 → JWT 자동 설정
await client.registerUser({ userId: 'user-123', nickname: '홍길동' });

// WebSocket 연결
await client.connect();

// 채팅 테스트
await client.sendTextMessage('room-id', '안녕하세요!');
```

> **주의**: `registerUser()` 는 개발 편의용 메서드입니다. 프로덕션에서 Client Key (`ck-`) 로 호출하면 서버가 403 을 반환합니다. 프로덕션에서는 아래 "프로덕션 인증 플로우" 를 따르세요.

---

## 프로덕션 인증 플로우 — Client Key + Backend JWT 발급

```
┌──────────────────┐         ┌──────────────────┐         ┌──────────────────┐
│ 최종 사용자         │         │  고객사 백엔드      │         │ TalkFlow 서버    │
│ (브라우저)         │         │                  │         │                  │
└────────┬─────────┘         └────────┬─────────┘         └────────┬─────────┘
         │                            │                            │
         │  1. 자사 서비스 로그인          │                            │
         ├───────────────────────────►│                            │
         │                            │                            │
         │                            │  2. POST /api/v1/users/auth│
         │                            │  X-API-KEY: sk-xxxx        │
         │                            │  Body: {userId, nickname}  │
         │                            ├───────────────────────────►│
         │                            │                            │
         │                            │  3. {accessToken}          │
         │                            │◄───────────────────────────┤
         │                            │                            │
         │  4. JWT 전달                │                            │
         │◄───────────────────────────┤                            │
         │                            │                            │
         │  5. SDK 초기화 (ck- + JWT)   │                            │
         │  6. WebSocket/REST         │                            │
         ├────────────────────────────┼───────────────────────────►│
```

### 고객사 backend 구현 예시 (Node.js)

```javascript
app.post('/api/chat-token', authenticateMyService, async (req, res) => {
    const { userId, nickname } = req.user;

    const response = await fetch('https://chat.vibe-x.app/api/v1/users/auth', {
        method: 'POST',
        headers: {
            'X-API-KEY': process.env.TALKFLOW_SERVER_KEY,  // sk-xxxx (환경변수)
            'X-PROJECT-ID': process.env.TALKFLOW_PROJECT_ID,
            'Content-Type': 'application/json'
        },
        body: JSON.stringify({ userId, nickname })
    });

    const data = await response.json();
    res.json({ jwtToken: data.data.accessToken });
});
```

### 브라우저 SDK 사용

```javascript
import TalkFlowClient from '@vibexnpm/talkflow';

// 1. 자사 backend 에서 JWT 받기
const { jwtToken } = await fetch('/api/chat-token').then(r => r.json());

// 2. SDK 초기화 — Client Key
const client = new TalkFlowClient({
    apiKey: 'ck-xxxx',             // Client Key (브라우저 노출 안전)
    projectId: 'your-project-id',
    env: 'production'
});

// 3. 연결 (JWT 를 connect() 파라미터로 전달)
await client.connect(jwtToken, { enablePush: true });
//                    ↑           ↑
//        setToken 자동 호출    웹 푸시 자동 활성화

// 4. 사용 — 방 진입은 enterRoom 한 번으로 (권장)
const detail = await client.enterRoom('room-id');
// 내부에서 subscribe → setActive → getRoom 을 race-free 순서로 자동 수행
// 다른 방 이동: await client.enterRoom('other-room-id')
// 리스트 화면 이동: client.clearActiveRoom()
```

### 재로그인 (다른 사용자로 로그인)

```javascript
await client.logout();                          // 기존 세션 종료
const { jwtToken } = await fetchNewJwt();       // 새 JWT 획득
await client.connect(jwtToken, { enablePush: true });  // 재연결 + 푸시 재등록
```

### 기존 방식 (수동 단계 분리) — 여전히 동작합니다

```javascript
// 단계별로 제어하고 싶을 때
await client.setToken(jwtToken);
await client.connect();
client.enablePushNotifications(); // non-blocking — 백그라운드에서 FCM 토큰 등록
```

### JWT 갱신

```javascript
const { jwtToken: newToken } = await fetch('/api/chat-token/refresh').then(r => r.json());
await client.setToken(newToken);  // 같은 사용자면 기존 연결 유지, 토큰만 갱신
```

---

## ID 구분 — `userId` vs `projectUserId`

TalkFlow 는 두 종류의 사용자 ID 를 사용합니다. 어디서 어느 것을 쓰는지 헷갈리지 않도록 구분하세요:

| ID | 발급 주체 | 위치 | 용도 |
|---|---|---|---|
| `userId` | TalkFlow 내부 (UUID) | JWT 페이로드 | SDK 내부 식별, 메시지 발신자 식별 |
| `projectUserId` | 고객사 (회원 ID) | `registerUser({ userId })` 인자 | 고객사 회원 시스템과 매핑 |

`registerUser({ userId: 'user-123' })` 의 `userId` 는 사실 **프로젝트 사용자 ID** (= `projectUserId`) 입니다. 서버가 내부 `userId` (UUID) 를 발급하여 JWT 에 담습니다.

```javascript
// 1. 고객사 회원 ID 로 등록
await client.registerUser({ userId: 'user-123', nickname: '홍길동' });

// 2. 채팅 메시지 페이로드
client.on('chatMessage', ({ message }) => {
    message.userId          // TalkFlow 내부 UUID (state merge key 로 사용)
    message.projectUserId   // 'user-123' — 고객사 회원 시스템 매핑용
});
```

→ **상태 merge key 는 `userId`**, **고객사 시스템 연동 키는 `projectUserId`** 입니다.

---

## 다음 읽을거리

- [connection.md](connection.md) — 연결 관리, 재연결 정책, JWT 토큰 lifecycle
- [chat.md](chat.md) — 채팅 메시지/방 사용법
- [push.md](push.md) — 푸시 알림 권한 lifecycle, 토큰 관리
- [webrtc.md](webrtc.md) — 음성/영상 통화
- [events.md](events.md) — 전체 이벤트 레퍼런스
- [errors.md](errors.md) — 에러 분류 및 처리
