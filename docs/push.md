# 푸시 알림

> TalkFlow SDK 의 웹 푸시 알림은 FCM (Firebase Cloud Messaging) 기반입니다. 권한 lifecycle, 토큰 관리, 서버 등록, 알림 클릭 라우팅까지 SDK 가 통합 처리합니다.

---

## 개요 — 푸시는 4개 레이어로 구성됩니다

호출자가 처리할 때 가장 헷갈리는 부분이 "어디까지가 어떤 레이어의 책임인가" 입니다. 다음 4개 레이어를 분리해서 이해하세요:

| 레이어 | 제어 주체 | 상태 조회 / 변경 |
|---|---|---|
| **1. 브라우저 권한** (`Notification.permission`) | OS / 브라우저 | `client.getPushPermissionState()` (조회) / `client.enablePushNotifications()` (요청) |
| **2. FCM 토큰 발급** | Firebase | `client.getPushToken()` (조회), `enablePushNotifications()` 내부 자동 |
| **3. 서버 디바이스 등록** | TalkFlow 서버 | `client.getMyDevices()`, `enablePushNotifications()` 내부 자동 |
| **4. 서버 측 수신 토글** (디바이스별 on/off) | TalkFlow 서버 | `client.setCurrentDeviceEnabled(bool)` |

→ 1번과 2-3번은 `enablePushNotifications()` 한 번 호출로 모두 처리됩니다. 4번은 등록된 디바이스의 수신 여부만 토글하는 별개 동작입니다.

---

## 1단계 — 서비스 워커 배치

`node_modules/@vibexnpm/talkflow/public/firebase-messaging-sw.js` 파일을 프로젝트의 public 폴더 루트에 복사합니다.

```bash
cp node_modules/@vibexnpm/talkflow/public/firebase-messaging-sw.js public/
```

> 서비스 워커는 브라우저 보안 정책상 **도메인 루트에서 서빙**되어야 하므로 이 단계는 필수입니다.

> **⚠️ SDK 업그레이드 시 주의**: SDK 의 SW 스키마 (IndexedDB 버전 등) 가 변경되는 버전에서는 `firebase-messaging-sw.js` 를 **반드시 새 버전으로 재복사** 해야 합니다. npm 패키지만 업그레이드하고 SW 파일을 교체하지 않으면 IndexedDB `VersionError` 로 cold-start 라우팅이 실패할 수 있습니다. 매 업그레이드마다 위 `cp` 명령 재실행을 권장합니다.

---

## 2단계 — 권한 상태에 따른 UI 분기

호출 **전에** 현재 권한 상태를 확인해서 UI 를 분기하세요.

### 두 메서드의 동기 / 비동기 차이

| 메서드 | 동작 | 결과 받는 법 |
|---|---|---|
| `client.getPushPermissionState()` | **동기** — 즉시 string 반환 | `const state = client.getPushPermissionState();` |
| `client.enablePushNotifications()` | **비동기** — `Promise<EnablePushResult>` 반환 | `await` 또는 `pushEnabled` / `pushFailed` 이벤트 |

→ 권한 상태 조회는 await 불필요. enable 결과는 await 또는 이벤트로 받아야 합니다.

### 권한 상태별 분기 (이벤트 리스너 + 분기)

`getPushPermissionState()` 는 SDK 인스턴스에 푸시가 초기화되지 않은 상태에서도 호출 가능합니다 (브라우저 표준 API 만 조회).

```javascript
// 1. 이벤트 리스너를 분기 전에 등록 — fire-and-forget 으로 호출할 경우 필수.
//    emit 시점에 리스너 없으면 놓칩니다.
client.on('pushEnabled', () => {
    console.log('푸시 활성화 완료');
    updateUI();
});
client.on('pushFailed', ({ reason, error }) => {
    if (reason === 'PERMISSION_DENIED') showSettingsGuide();
    else if (reason === 'UNSUPPORTED_BROWSER') hidePushSection();
    else console.warn('푸시 활성화 실패:', reason);
});

// 2. 권한 상태 동기 조회 후 분기
const state = client.getPushPermissionState();  // 'granted' | 'default' | 'denied' | 'unsupported'

switch (state) {
    case 'granted':
        // 이미 허용됨 → 자동 활성화 (권한창 안 뜸, 토큰 등록만 진행)
        // fire-and-forget 으로 호출. 결과는 위 'pushEnabled' / 'pushFailed' 리스너로 받음.
        client.enablePushNotifications();
        break;

    case 'default':
        // 아직 안 물어봄 → "알림 받기" 버튼 노출, 사용자 클릭 시 호출 (아래 패턴 B)
        showEnableButton();
        break;

    case 'denied':
        // 거부됨 → enable 호출하지 않음 (브라우저 정책상 권한창 안 뜸)
        showSettingsGuide();
        break;

    case 'unsupported':
        // Notification / ServiceWorker 미지원 (Safari iOS 등) → 푸시 UI 숨김
        hidePushSection();
        break;
}
```

> **fire-and-forget 시 결과 받는 법은 두 가지**: ① 위처럼 `pushEnabled` / `pushFailed` 이벤트 리스너 사전 등록, ② 또는 `await client.enablePushNotifications()` 으로 결과 객체 받기. UI 차단을 막아야 하는 자동 활성화 경로에서는 ①, 사용자 액션처럼 결과를 그 자리에서 분기해야 하는 경우에는 ② 권장.

| 상태 | 의미 | enable 호출 시 동작 |
|---|---|---|
| `granted` | 이미 허용 | 권한창 안 뜸, 즉시 토큰 등록 진행 |
| `default` | 아직 묻지 않음 | 권한창 표시, 사용자 응답 대기 |
| `denied` | 거부됨 | 즉시 `PERMISSION_DENIED` 로 실패 (브라우저 정책상 권한창 안 뜸) |
| `unsupported` | Notification / SW 미지원 환경 | `UNSUPPORTED_BROWSER` 로 즉시 실패 |

---

## 3단계 — 푸시 활성화 호출 패턴

`enablePushNotifications()` 는 **throw 하지 않습니다.** 항상 결과 객체를 Promise 로 반환합니다. fire-and-forget 으로 호출해도 unhandled rejection 이 발생하지 않으므로 안전합니다.

### 패턴 A — 자동 활성화 (비차단, fire-and-forget)

`connect()` 직후 또는 페이지 로드 시 자동 활성화. **메인 흐름 (UI 렌더링) 을 차단하지 않습니다.**

```javascript
// 1. 리스너를 connect 전에 등록 — emit 시점에 리스너가 없으면 놓칩니다.
client.on('pushEnabled', () => {
    console.log('푸시 활성화 완료');
});
client.on('pushFailed', ({ reason, error }) => {
    if (reason === 'PERMISSION_DENIED') showSettingsGuide();
    else if (reason === 'UNSUPPORTED_BROWSER') hidePushSection();
    else console.warn('푸시 활성화 실패:', reason);
});

// 2. connect 옵션으로 자동 활성화
await client.connect(jwtToken, { enablePush: true });

// 또는 명시적 호출 (await 없이)
client.enablePushNotifications();  // Promise 반환되지만 무시 → non-blocking
```

> **⚠️ 리스너 등록 타이밍**: 자동 활성화 패턴에서는 `connect()` / `enablePushNotifications()` 호출 **전에** 반드시 `pushFailed` 리스너를 등록해야 합니다. 즉시 emit 되는 실패 (예: `PERMISSION_DENIED`, `UNSUPPORTED_BROWSER`) 를 놓치지 않습니다.

### 패턴 B — 사용자 액션 (await 로 즉시 결과 받기)

버튼 클릭 등 사용자 명시적 액션에서는 await 로 결과를 그 자리에서 받아 UI 분기에 사용:

```javascript
button.addEventListener('click', async () => {
    const result = await client.enablePushNotifications();

    if (result.ok) {
        showToast('알림이 활성화되었습니다');
    } else {
        switch (result.reason) {
            case 'PERMISSION_DENIED':
                showSettingsGuide();
                break;
            case 'TOKEN_FAILED':
            case 'SERVER_REGISTER_FAILED':
                showRetryDialog();
                break;
            case 'UNSUPPORTED_BROWSER':
                showToast('이 브라우저는 푸시 알림을 지원하지 않습니다');
                break;
            default:
                showToast('알림 활성화 실패: ' + result.reason);
        }
    }
});
```

### 결과 객체 (`EnablePushResult`) 구조

```typescript
type EnablePushResult =
    | { ok: true; alreadyEnabled?: boolean }
    | { ok: false; reason: PushErrorReason; error: Error };
```

`alreadyEnabled: true` 는 SDK 내부에서 이미 활성화된 상태에서 재호출했을 때 반환됩니다 (중복 호출 안전).

---

## 포그라운드 메시지 수신

앱이 활성 탭일 때 도착하는 푸시는 OS 알림으로 표시되지 않고 SDK 가 `'pushNotification'` 이벤트로 전달합니다. 호출자가 인앱 토스트 등으로 표시하세요.

```javascript
client.on('pushNotification', ({ title, body, data }) => {
    showInAppNotification(title, body, data.roomId);
});
```

> **자동 suppress**: 사용자가 현재 보고 있는 채팅방의 메시지는 자동으로 무시됩니다 (`client.chat.getActiveRoom()` 와 일치하는 `data.roomId` 인 경우).

> **멀티테넌트 격리**: 다른 `projectId` 의 메시지는 자동으로 무시됩니다. 같은 브라우저에 여러 프로젝트의 SDK 인스턴스가 있어도 서로 간섭하지 않습니다.

---

## 알림 클릭 시 채팅방 이동 (SPA 라우팅)

백그라운드 알림 클릭 시:
- 앱이 이미 열려 있으면 서비스 워커가 `postMessage` 로 `roomId` 를 전달합니다.
- 앱이 완전히 닫혀 있으면 SW 가 `roomId` 를 IndexedDB (`talkflowPush` DB) 에 임시 저장하고 앱을 엽니다. 같은 DB 에 SDK 가 웹 푸시용 `deviceId` 도 저장합니다 (localStorage 대신 IndexedDB 사용 — XSS 방어).

고객 앱은 `message` 이벤트와 `consumePendingRoom()` 둘 다 처리하면 warm / cold start 를 모두 커버합니다.

```javascript
// React/Vue 앱의 최상위 컴포넌트에서 1회 등록
navigator.serviceWorker.addEventListener('message', (event) => {
    if (event.data.type === 'NAVIGATE_TO_ROOM') {
        router.push(`/chat/${event.data.roomId}`);
    }
});

// cold start — 앱이 알림 클릭으로 처음 열린 경우 pending room 소비
const pendingRoomId = await client.consumePendingRoom();
if (pendingRoomId) {
    router.push(`/chat/${pendingRoomId}`);
}
```

> **참고**: 서버가 `data.url` 을 보내지 않으면 SW 는 자신의 scope URL 로 앱을 연 뒤, 저장해 둔 pending `roomId` 를 SDK 의 `consumePendingRoom()` 으로 복구합니다.

---

## 디바이스별 푸시 on/off (레이어 4)

사용자는 디바이스마다 알림 수신 여부를 개별 토글할 수 있습니다. 서버는 `enabled=false` 디바이스를 발송 대상에서 자동 제외합니다. 같은 사용자의 다른 디바이스는 영향받지 않으므로 "회의 중 PC 만 끄기" 같은 유연한 제어가 가능합니다.

```javascript
// 내 디바이스 목록 조회 (관리 UI 용)
const devices = await client.getMyDevices();
// devices = [{ deviceId, deviceType, enabled, createdAt }, ...]
// 보안상 deviceToken 은 응답에 포함되지 않습니다.

// 현재 디바이스 토글 (가장 일반적인 사용)
await client.setCurrentDeviceEnabled(false);  // 이 브라우저에선 알림 안 받기
await client.setCurrentDeviceEnabled(true);   // 다시 받기

// 특정 디바이스 토글 (예: 설정 UI 에서 다른 디바이스 끄기)
await client.setDeviceEnabled('device-uuid', false);
```

> 위 메서드는 `client.pushManager.setCurrentDeviceEnabled(...)` 처럼 직접 접근도 동일하게 동작합니다 (하위 호환). 다른 SDK API (`client.chat.*` / `client.webrtc.*`) 와 일관된 **flat 사용을 권장** — `client.setCurrentDeviceEnabled(...)`.

> - 재등록 (같은 브라우저에서 재로그인 후 `enablePushNotifications()` 재호출) 시에도 기존 `enabled` 상태는 보존됩니다. 서버의 upsert 로직이 insert 시점에만 기본값(true) 을 설정합니다.
> - 본인 소유가 아닌 `deviceId` 로 `setDeviceEnabled` 호출 시 서버가 **404** 로 응답합니다 (JWT userId 기반 소유자 검증).

---

## 메서드 레퍼런스 (전부 `client.X()` 형태)

| 메서드 | 반환 | 설명 |
|---|---|---|
| `getPushPermissionState()` | `'granted' \| 'denied' \| 'default' \| 'unsupported'` | 브라우저 권한 상태 조회. SDK 초기화 전에도 호출 가능. |
| `enablePushNotifications(opts?)` | `Promise<EnablePushResult>` | 푸시 활성화 (권한 + 토큰 + 서버 등록). throw 하지 않음. |
| `isPushEnabled()` | `boolean` | SDK 내부 활성화 상태. 페이지 로드 직후엔 항상 false. |
| `getPushToken()` | `string \| null` | 현재 발급된 FCM 토큰. |
| `getMyDevices()` | `Promise<PushDeviceInfo[]>` | 내 디바이스 목록 (관리 UI 용). |
| `setCurrentDeviceEnabled(bool)` | `Promise<void>` | 현재 디바이스 수신 토글. |
| `setDeviceEnabled(id, bool)` | `Promise<void>` | 특정 디바이스 수신 토글. |
| `consumePendingRoom()` | `Promise<string \| null>` | 알림 클릭으로 저장된 pending roomId 소비. |
| `resetPush()` | `void` | 푸시 상태 초기화 (logout 시 자동 호출됨). |

---

## 이벤트 레퍼런스

| 이벤트 | 페이로드 | 발생 시점 |
|---|---|---|
| `pushEnabled` | — | 활성화 성공 (FCM 토큰 발급 + 서버 등록 완료) |
| `pushFailed` | `{ reason, error }` | 활성화 실패 — 사유는 아래 `PushErrorReason` 참고 |
| `pushNotification` | `{ title, body, data }` | 포그라운드 푸시 수신 (현재 방 / 다른 프로젝트 자동 suppress) |

---

## 에러 분류 (`PushErrorReason`)

`pushFailed` 이벤트와 `EnablePushResult.reason` 에서 사용되는 분류값:

| `reason` | 발생 원인 | 권장 호출자 처리 |
|---|---|---|
| `UNSUPPORTED_BROWSER` | `Notification` 또는 `ServiceWorker` 미지원 (Safari iOS 등) | 푸시 UI 영구 숨김 |
| `FIREBASE_NOT_INSTALLED` | `firebase` 패키지 미설치 | `npm install firebase` 안내 (개발 단계 에러) |
| `SW_REGISTER_FAILED` | `firebase-messaging-sw.js` 누락/접근 불가 | 서비스 워커 배치 단계 재확인 |
| `PERMISSION_DENIED` | 브라우저 알림 권한 거부 (이번 거부 또는 이미 거부 상태) | "브라우저 설정에서 허용해주세요" 가이드 |
| `TOKEN_FAILED` | FCM 토큰 발급 실패 (네트워크, FCM 서버 장애 등) | 재시도 다이얼로그 |
| `SERVER_REGISTER_FAILED` | TalkFlow 서버 디바이스 등록 실패 (네트워크, 서버 5xx) | 재시도 다이얼로그 |
| `NO_TOKEN` | JWT 토큰 미설정 상태에서 호출 | `setToken()` / `connect(jwt)` 선행 |
| `UNKNOWN` | 위 분류에 포함되지 않은 예상치 못한 에러 | 로깅 + 일반 안내 |

### 런타임 enum 사용

문자열 리터럴 대신 `PushErrorCode` 상수로 분기하면 오타에 안전합니다:

```javascript
import { PushErrorCode } from '@vibexnpm/talkflow';

if (result.reason === PushErrorCode.PERMISSION_DENIED) {
    showSettingsGuide();
}
```

> `NO_TOKEN`, `UNKNOWN` 은 PushManager 외부에서 부여되는 코드라 `PushErrorCode` enum 에는 포함되지 않습니다 — 문자열 리터럴로 비교하세요.

---

## `enablePushNotifications(options)` 옵션

인자 없이 호출하면 SDK 내장 TalkFlow Firebase 설정으로 동작합니다. 아래 옵션은 **테스트/검증 목적의 고급 옵션**이며 일반 사용 시 생략하세요.

| 옵션 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `firebaseConfig` | `object` | TalkFlow 내장 설정 | Firebase 앱 초기화 설정. SDK 내부에서 `'talkflow'` named app 으로 분리 초기화하므로 고객 앱의 기존 Firebase 와 충돌하지 않음. |
| `vapidKey` | `string` | TalkFlow 내장 키 | FCM Web Push 용 VAPID 공개키. |
| `serviceWorkerPath` | `string` | `'/firebase-messaging-sw.js'` | Firebase 서비스 워커 경로. public 폴더 기준 절대경로. SPA 의 base path 가 다른 경우 변경 필요. |

```javascript
// 일반 사용 (권장) — 모든 옵션 생략, TalkFlow 내장 Firebase 사용
client.enablePushNotifications();

// 서비스 워커 경로만 변경 (예: SPA 가 /app 하위에 배포된 경우)
client.enablePushNotifications({
    serviceWorkerPath: '/app/firebase-messaging-sw.js'
});
```

> **고객사 자체 Firebase 사용 불가**: `firebaseConfig` / `vapidKey` 를 고객사 자체 Firebase 값으로 덮어써도 **푸시는 발송되지 않습니다**. TalkFlow 서버는 단일 Firebase 프로젝트에서 메시지를 발송하므로, FCM 토큰은 반드시 TalkFlow Firebase 프로젝트에 종속되어야 합니다. 이 두 옵션은 SDK 내부 Firebase 검증/디버깅 용도이며 프로덕션에서는 기본값을 사용하세요.

---

## 권장 호출 시점

`Notification.requestPermission()` 은 브라우저 정책상 **사용자 제스처 (클릭 / 탭) 안에서 호출**하는 것이 가장 안전합니다. 일부 브라우저는 사용자 제스처가 없으면 권한창 자체를 띄우지 않거나 자동으로 거부할 수 있습니다.

### 권장 — 명시적 사용자 액션

```javascript
enablePushButton.onclick = async () => {
    const result = await client.enablePushNotifications();
    // 결과에 따라 UI 분기
};
```

### 비권장 — 페이지 로드 직후 자동 호출

```javascript
// ❌ 페이지 로드 즉시 권한창 띄우기 — 사용자 경험 나쁨, 거부율 높음
await client.connect(jwtToken, { enablePush: true });
```

> 권한이 한 번 거부되면 브라우저 정책상 같은 도메인에서 `Notification.requestPermission()` 을 다시 호출해도 권한창이 뜨지 않습니다. 사용자가 **브라우저 사이트 설정에서 직접 허용해야** 복구 가능합니다. 거부 후 첫 활성화 흐름을 깨지 않도록 사용자 액션 시점에 호출하는 것이 중요합니다.

---

## CDN 사용 시

CDN 으로 SDK 를 로드하는 경우, Firebase 도 별도 로드해야 합니다 (`enablePushNotifications` 가 동적 import 로 firebase 패키지를 찾기 때문). NPM 사용 시에는 자동 처리되므로 이 단계 불필요.

```html
<!-- Firebase SDK -->
<script type="module">
  import { initializeApp } from 'https://www.gstatic.com/firebasejs/10.7.0/firebase-app.js';
  import { getMessaging } from 'https://www.gstatic.com/firebasejs/10.7.0/firebase-messaging.js';
  // SDK 가 자동 detect 하도록 글로벌 노출 (CDN 환경 한정)
  window.__firebase = { initializeApp, getMessaging };
</script>
```

---

## 하이브리드 앱 (WebView) 통합

이 JS SDK 는 **브라우저 / WebView 환경의 JavaScript 전용**입니다. 웹 푸시 (FCM Web Push) 는 브라우저 Service Worker 가 살아있을 때만 동작하므로, **하이브리드 앱 안에서는 SW 가 무용지물**입니다 (앱 종료 후 SW 도 죽음).

→ **하이브리드 앱에서는 JS SDK 의 푸시 기능을 비활성화**하고, **Native 가 직접 APNs / FCM Android 토큰을 받아 서버에 등록**해야 합니다.

### 전체 그림

```
┌─ 순수 웹 (브라우저) ────────────────────┐    ┌─ 하이브리드 앱 (WebView) ──────────┐
│                                          │    │                                     │
│  client.enablePushNotifications();       │    │  Native:                            │
│      ↓                                    │    │   - APNs / FCM 토큰 발급            │
│  FCM Web Push (Service Worker)            │    │   - POST /api/v1/push/devices       │
│   - 브라우저 살아있을 때만 동작            │    │     deviceType: AOS / IOS           │
│                                          │    │                                     │
│                                          │    │  WebView 안 JS:                     │
│                                          │    │   - enablePushNotifications() 스킵  │
└──────────────────────────────────────────┘    └─────────────────────────────────────┘
```

같은 사용자가 **웹 + 앱 동시** 사용 시 **양쪽 모두 푸시 수신** (Slack / WhatsApp 표준 동작). 디바이스별 on/off 는 [`setCurrentDeviceEnabled`](#디바이스별-푸시-onoff-레이어-4) 로 제어.

---

### 1. 웹 SDK 호출자 측 — 환경 감지하여 푸시 호출 스킵

```javascript
// 하이브리드 앱 안인지 감지 — Native 가 WebView 초기화 시 마커 주입
const isInsideNativeApp = !!window.__VIBEX_NATIVE__;

if (!isInsideNativeApp) {
    // 순수 브라우저 — 기존 흐름대로 SDK 가 웹 푸시 처리
    enablePushButton.onclick = async () => {
        const result = await client.enablePushNotifications();
        if (!result.ok && result.reason === 'PERMISSION_DENIED') {
            showSettingsGuide();
        }
    };
} else {
    // 앱 안 — 푸시 UI 자체 숨김 (Native 가 OS 권한 다이얼로그로 처리)
    pushSettingsSection.style.display = 'none';
}
```

> 마커 이름은 호출자 자유 — `__VIBEX_NATIVE__` 는 예시. 자기 앱 컨벤션에 맞게.

---

### 2. Android (Kotlin) 통합

**WebView 초기화 시 마커 주입**:

```kotlin
import android.webkit.WebView

class ChatActivity : AppCompatActivity() {
    private lateinit var webView: WebView

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        webView = findViewById(R.id.webView)
        webView.settings.javaScriptEnabled = true

        // 페이지 로드 직후 마커 주입
        webView.webViewClient = object : WebViewClient() {
            override fun onPageStarted(view: WebView, url: String?, favicon: Bitmap?) {
                view.evaluateJavascript(
                    """
                    window.__VIBEX_NATIVE__ = {
                        platform: 'AOS',
                        appVersion: '${BuildConfig.VERSION_NAME}'
                    };
                    """.trimIndent(),
                    null
                )
            }
        }

        webView.loadUrl("https://chat.vibe-x.app")
    }
}
```

**FCM 토큰 발급 + 서버 등록**:

```kotlin
import com.google.firebase.messaging.FirebaseMessaging
import okhttp3.*

class PushTokenRegistrar(
    private val apiKey: String,
    private val projectId: String,
    private val jwt: String,
    private val deviceId: String  // SharedPreferences UUID 등 앱이 관리
) {
    private val client = OkHttpClient()

    fun register() {
        FirebaseMessaging.getInstance().token.addOnSuccessListener { token ->
            val body = """
                {
                    "deviceToken": "$token",
                    "deviceType": "AOS",
                    "deviceId": "$deviceId"
                }
            """.trimIndent()

            val request = Request.Builder()
                .url("https://chat.vibe-x.app/api/v1/push/devices")
                .post(body.toRequestBody("application/json".toMediaType()))
                .addHeader("X-API-KEY", apiKey)
                .addHeader("X-PROJECT-ID", projectId)
                .addHeader("Authorization", "Bearer $jwt")
                .build()

            client.newCall(request).enqueue(object : Callback {
                override fun onFailure(call: Call, e: IOException) {
                    Log.e("Push", "토큰 등록 실패", e)
                }
                override fun onResponse(call: Call, response: Response) {
                    response.close()
                }
            })
        }
    }
}
```

> `firebase_messaging` 의존성 + `google-services.json` 등 Firebase 표준 설정 필요. Android 표준 흐름.

---

### 3. iOS (Swift) 통합

**WKWebView 초기화 시 마커 주입**:

```swift
import WebKit

class ChatViewController: UIViewController, WKNavigationDelegate {
    var webView: WKWebView!

    override func viewDidLoad() {
        super.viewDidLoad()

        let config = WKWebViewConfiguration()
        let appVersion = Bundle.main.infoDictionary?["CFBundleShortVersionString"] as? String ?? "unknown"

        let script = WKUserScript(
            source: """
            window.__VIBEX_NATIVE__ = {
                platform: 'IOS',
                appVersion: '\(appVersion)'
            };
            """,
            injectionTime: .atDocumentStart,
            forMainFrameOnly: true
        )
        config.userContentController.addUserScript(script)

        webView = WKWebView(frame: view.bounds, configuration: config)
        view.addSubview(webView)
        webView.load(URLRequest(url: URL(string: "https://chat.vibe-x.app")!))
    }
}
```

**APNs 토큰 발급 + 서버 등록**:

```swift
import UIKit

extension AppDelegate {
    func application(_ application: UIApplication,
                     didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
        let tokenString = deviceToken.map { String(format: "%02x", $0) }.joined()
        registerPushToken(tokenString)
    }

    private func registerPushToken(_ token: String) {
        guard let url = URL(string: "https://chat.vibe-x.app/api/v1/push/devices") else { return }
        var request = URLRequest(url: url)
        request.httpMethod = "POST"
        request.setValue("application/json", forHTTPHeaderField: "Content-Type")
        request.setValue(apiKey, forHTTPHeaderField: "X-API-KEY")
        request.setValue(projectId, forHTTPHeaderField: "X-PROJECT-ID")
        request.setValue("Bearer \(jwt)", forHTTPHeaderField: "Authorization")

        let body: [String: Any] = [
            "deviceToken": token,
            "deviceType": "IOS",
            "deviceId": iosDeviceId  // UserDefaults 의 UUID 등 앱이 관리
        ]
        request.httpBody = try? JSONSerialization.data(withJSONObject: body)

        URLSession.shared.dataTask(with: request) { _, response, error in
            if let error = error {
                print("푸시 토큰 등록 실패: \(error)")
            }
        }.resume()
    }
}
```

> APNs 인증서 (`.p8` 키) 또는 FCM iOS 설정 필요. iOS 표준 흐름.

---

### 4. Flutter (Dart) 통합

**의존성 (`pubspec.yaml`)**:
```yaml
dependencies:
  webview_flutter: ^4.4.0
  firebase_messaging: ^14.7.0
  http: ^1.1.0
```

**WebView 초기화 시 마커 주입**:

```dart
import 'package:flutter/material.dart';
import 'package:webview_flutter/webview_flutter.dart';

class ChatScreen extends StatefulWidget {
  const ChatScreen({super.key});
  @override
  State<ChatScreen> createState() => _ChatScreenState();
}

class _ChatScreenState extends State<ChatScreen> {
  late final WebViewController controller;

  @override
  void initState() {
    super.initState();
    controller = WebViewController()
      ..setJavaScriptMode(JavaScriptMode.unrestricted)
      ..setNavigationDelegate(NavigationDelegate(
        onPageStarted: (url) async {
          // 페이지 로드 직후 마커 주입
          // platform 분기 — TargetPlatform 으로 AOS / IOS 결정
          final platform = Theme.of(context).platform == TargetPlatform.iOS ? 'IOS' : 'AOS';
          await controller.runJavaScript('''
            window.__VIBEX_NATIVE__ = {
              platform: '$platform',
              appVersion: '1.0.0'
            };
          ''');
        },
      ))
      ..loadRequest(Uri.parse('https://chat.vibe-x.app'));
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(body: WebViewWidget(controller: controller));
  }
}
```

**FCM 토큰 발급 + 서버 등록**:

```dart
import 'dart:convert';
import 'dart:io' show Platform;
import 'package:firebase_messaging/firebase_messaging.dart';
import 'package:http/http.dart' as http;

class PushTokenRegistrar {
  final String apiKey;
  final String projectId;
  final String jwt;
  final String deviceId;

  PushTokenRegistrar({
    required this.apiKey,
    required this.projectId,
    required this.jwt,
    required this.deviceId,
  });

  Future<void> register() async {
    // iOS 는 권한 요청 필요
    if (Platform.isIOS) {
      await FirebaseMessaging.instance.requestPermission(
        alert: true,
        badge: true,
        sound: true,
      );
    }

    final token = await FirebaseMessaging.instance.getToken();
    if (token == null) return;

    final deviceType = Platform.isIOS ? 'IOS' : 'AOS';
    final response = await http.post(
      Uri.parse('https://chat.vibe-x.app/api/v1/push/devices'),
      headers: {
        'Content-Type': 'application/json',
        'X-API-KEY': apiKey,
        'X-PROJECT-ID': projectId,
        'Authorization': 'Bearer $jwt',
      },
      body: jsonEncode({
        'deviceToken': token,
        'deviceType': deviceType,
        'deviceId': deviceId,
      }),
    );

    if (response.statusCode >= 400) {
      throw Exception('푸시 토큰 등록 실패: ${response.statusCode}');
    }
  }
}
```

> iOS 는 APNs 권한 요청 필수. Firebase 의 `requestPermission()` 으로 처리. Android 13+ 도 `POST_NOTIFICATIONS` 런타임 권한 필요 — `permission_handler` 패키지로 처리 권장.

---

### 통합 체크리스트

| 항목 | 확인 |
|---|---|
| WebView 초기화 시 `window.__VIBEX_NATIVE__` 마커 주입 | ✅ |
| 웹 SDK 호출자가 마커 감지 후 `enablePushNotifications()` 스킵 | ✅ |
| Native 가 APNs / FCM 토큰 발급 | ✅ |
| Native 가 `POST /api/v1/push/devices` 직접 호출 (`deviceType: AOS/IOS`) | ✅ |
| `deviceId` 는 앱이 자체 관리 (UserDefaults / SharedPreferences UUID 권장) | ✅ |
| 알림 클릭 시 라우팅 — Native 가 처리 후 WebView 의 채팅방으로 navigate | ✅ |

---

### 주의 — 알림 클릭 라우팅

Native push 클릭 시 OS 가 앱을 띄우므로, **Native 측에서 `roomId` 를 추출하여 WebView 의 해당 방으로 navigate** 해야 합니다.

```kotlin
// Android — FirebaseMessagingService.onMessageReceived 또는 PendingIntent
val roomId = remoteMessage.data["roomId"]
if (roomId != null) {
    webView.evaluateJavascript("window.location.hash = '/chat/$roomId';", null)
}
```

```swift
// iOS — UNUserNotificationCenterDelegate
func userNotificationCenter(_ center: UNUserNotificationCenter,
                            didReceive response: UNNotificationResponse,
                            withCompletionHandler completionHandler: @escaping () -> Void) {
    if let roomId = response.notification.request.content.userInfo["roomId"] as? String {
        webView.evaluateJavaScript("window.location.hash = '/chat/\(roomId)';")
    }
    completionHandler()
}
```

WebView 라우팅 패턴은 SPA 의 `consumePendingRoom()` 과 별개 — Native 가 직접 hash / postMessage 로 navigate.

---

## 로그아웃 / 사용자 전환

`client.logout()` 호출 시 푸시 상태는 자동 정리됩니다 (`resetPush()` 내부 호출). 별도 정리 코드 불필요.

수동 정리가 필요한 경우 (예: 사용자 전환):

```javascript
client.resetPush();  // 포그라운드 리스너 / FCM 토큰 / SW projectId 등록 해제
```
