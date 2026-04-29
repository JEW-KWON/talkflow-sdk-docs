# 연결 관리

> WebSocket 연결, 재연결, JWT 토큰 lifecycle, 환경 설정. 인증 자체는 [getting-started.md](getting-started.md) 참고.

---

## 연결 / 종료 흐름

```javascript
// 연결
await client.connect(jwtToken);                          // 기본
await client.connect(jwtToken, { enablePush: true });    // 푸시 자동 활성화 함께

// 종료
await client.disconnect();   // 연결만 끊기 (토큰 유지)
await client.logout();       // 서버 로그아웃 + 연결 종료 + 토큰 폐기 + 푸시 reset
```

`connect()` 는 다음을 순서대로 처리합니다:

1. JWT 설정 (`setToken` 자동 호출)
2. JWT 만료 검증
3. 서브 클라이언트 초기화 (없으면)
4. WebSocket 연결
5. WebRTC 수신 통화 활성화
6. (옵션) 채팅방 리스트 자동 구독 (`autoSubscribeRoomList: true` 기본)
7. (옵션) 푸시 알림 활성화 (`enablePush: true` 시)

---

## 설정 옵션

```javascript
const client = new TalkFlowClient({
    // 필수
    apiKey: 'your-api-key',
    projectId: 'your-project-id',

    // 선택
    jwtToken: 'your-jwt-token',   // JWT 토큰 (사용자 등록 후 자동 설정 가능)
    env: 'production',            // 환경 설정 (아래 참조)
    useSockJS: true,              // SockJS 사용 (기본: true)
    reconnectDelay: 5000,         // 재연결 지연 ms (기본: 5000)
    maxReconnectAttempts: 10,     // 최대 재연결 시도 (기본: 10)
    autoSubscribeRoomList: true,  // connect 시 채팅방 리스트 자동 구독 (기본: true, 카톡 스타일)
    logLevel: TalkFlowClient.LogLevel.WARN,  // 로그 레벨

    // ICE 서버 설정 (WebRTC) - 선택
    // 지정하지 않으면 서버에서 TURN credentials 자동 발급
    iceServers: [
        { urls: 'stun:stun.l.google.com:19302' },
        {
            urls: 'turn:turn.example.com:3478',
            username: 'user',
            credential: 'pass'
        }
    ]
});
```

---

## 환경 설정

`env` 옵션으로 개발/스테이징/운영 환경을 자동 분기합니다.

```javascript
import { Environment } from '@vibexnpm/talkflow';

new TalkFlowClient({ apiKey, projectId, env: Environment.PRODUCTION });  // 기본
new TalkFlowClient({ apiKey, projectId, env: Environment.STAGING });
new TalkFlowClient({ apiKey, projectId, env: Environment.DEVELOPMENT });

// 또는 문자열
new TalkFlowClient({ apiKey, projectId, env: 'production' });
```

| 환경 | 값 |
|------|------|
| 운영 (기본값) | `production` |
| 스테이징 | `staging` |
| 개발 | `development` |

---

## 재연결 정책

`maxReconnectAttempts` 에 도달하면 SDK 가 **실제로 재연결 시도를 중단**하고 `connectionError` 이벤트를 발행합니다. 이 상태에서 복구가 필요하면 `client.connect()` 를 명시적으로 재호출하세요.

```javascript
client.on('connectionError', (error) => {
    if (error.type === 'CONNECTION_LOST') {
        // max reconnect 초과 — 네트워크 회복 후 수동 재연결
        showOfflineBanner();
        retryButton.onclick = () => client.connect();
    }
});
```

> **변경 이력 (v2.0.2+)**: 이전 버전에서는 `maxReconnectAttempts` 초과 시 내부 STOMP 루프가 계속 재연결을 시도하여 옵션이 실질적으로 무시됐습니다. 이제는 옵션이 정확히 동작하므로, 무한 재시도에 의존하던 코드가 있다면 위와 같이 수동 복구 패턴을 추가하세요.

---

## JWT 토큰 관리

```javascript
// 토큰 직접 설정
await client.setToken('new-jwt-token');

// 토큰 업데이트 (setToken과 동일)
client.updateToken('new-jwt-token');

// 만료 확인
import { isJWTExpired, getJWTRemainingTime, decodeJWTPayload } from '@vibexnpm/talkflow';

if (isJWTExpired(token, 60)) {  // 60초 이내 만료
    // 토큰 갱신 로직
}

const remainingMs = getJWTRemainingTime(token);

const payload = decodeJWTPayload(token);  // { sub: 'user-id', exp: ..., ... }
```

### `setToken()` 의 동작

| 시나리오 | 동작 |
|---|---|
| 첫 호출 (서브 클라이언트 미초기화) | 서브 클라이언트 생성 |
| 같은 사용자 (userId 동일) | 토큰만 갱신, 기존 연결 유지 |
| 다른 사용자 (userId 변경) | 기존 연결 종료 → 푸시 reset → 서브 클라이언트 재초기화 |

→ 사용자 전환 시 `client.logout()` 후 `client.connect(newJwt)` 권장 (명시적).

---

## 상태 확인

```javascript
// 토큰 보유 여부
client.hasToken();  // boolean

// 연결 준비 상태 (토큰 설정 후)
client.isReady();   // boolean

// 연결 상태
client.isConnected();  // boolean

// 현재 연결 상태 문자열
client.getState();  // 'disconnected' | 'connecting' | 'connected' | 'reconnecting' | 'error'

// 현재 사용자 ID
client.getUserId();  // 내부 userId (UUID)

// 초기화 상태 확인
client.isInitialized();  // boolean

// 전체 상태
client.getStatus();
// {
//   initialized: true,
//   ready: true,
//   hasToken: true,
//   connectionState: 'connected',
//   isConnected: true,
//   userId: 'user-123',
//   chat: { subscribedRooms: [...] },
//   webrtc: { isInCall: false, ... }
// }
```

---

## 로그 레벨

```javascript
import { LogLevel } from '@vibexnpm/talkflow';

client.setLogLevel(LogLevel.DEBUG);  // 모든 로그
client.setLogLevel(LogLevel.INFO);   // 정보 이상
client.setLogLevel(LogLevel.WARN);   // 경고 이상 (기본)
client.setLogLevel(LogLevel.ERROR);  // 에러만
client.setLogLevel(LogLevel.NONE);   // 로그 없음
```

생성자에서도 지정 가능:

```javascript
new TalkFlowClient({
    apiKey, projectId,
    logLevel: LogLevel.DEBUG
});
```

---

## 연결 이벤트

| 이벤트 | 페이로드 | 발생 시점 |
|---|---|---|
| `stateChange` | `{ state, prevState }` | 연결 상태 전이 시 (모든 상태 변화) |
| `connected` | — | WebSocket 연결 완료 |
| `disconnected` | — | 연결 종료 |
| `reconnecting` | `{ attempt }` | 재연결 시도 중 (`attempt` = 시도 횟수) |
| `connectionError` | `Error` | 연결 실패 또는 재시도 한계 초과 |
| `tokenSet` | `{ userId }` | `setToken()` / `connect(jwt)` 완료 |
| `loggedOut` | — | `logout()` 완료 |

```javascript
client.on('connected', () => console.log('연결됨'));
client.on('reconnecting', ({ attempt }) => console.log(`재연결 ${attempt}회차`));
client.on('connectionError', (error) => handleError(error));
```

전체 이벤트 리스트는 [events.md](events.md) 참고.

---

## 리소스 정리

```javascript
await client.destroy();
// disconnect → 서브 클라이언트 destroy → 모든 리스너 제거
```

페이지 unmount 시 호출하면 메모리 누수 방지.
