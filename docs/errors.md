# 에러 분류 및 처리

> 각 도메인의 에러 코드, HTTP 상태 코드, 입력 제약. 도메인별 처리 가이드는 해당 도메인 문서 참고.

---

## 푸시 알림 에러 (`PushErrorReason`)

`pushFailed` 이벤트와 `EnablePushResult.reason` 에서 사용:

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

### `PushErrorCode` 런타임 enum 사용

```javascript
import { PushErrorCode } from '@vibexnpm/talkflow';

const result = await client.enablePushNotifications();
if (!result.ok && result.reason === PushErrorCode.PERMISSION_DENIED) {
    showSettingsGuide();
}
```

> `NO_TOKEN`, `UNKNOWN` 은 PushManager 외부에서 부여되는 코드라 `PushErrorCode` enum 에는 포함되지 않습니다 — 문자열 리터럴로 비교하세요.

상세 사용은 [push.md](push.md) 참고.

---

## 연결 에러 (`ErrorTypes`)

```javascript
import { ErrorTypes } from '@vibexnpm/talkflow';

client.on('connectionError', (error) => {
    switch (error.type) {
        case ErrorTypes.CONNECTION_LOST:        /* 재연결 한계 초과 */ break;
        case ErrorTypes.JWT_EXPIRED:            /* JWT 만료 → 재발급 */ break;
        case ErrorTypes.UNAUTHORIZED:           /* 401 — 인증 실패 */ break;
        // ...
    }
});
```

### 전체 분류

| `type` | 발생 원인 |
|---|---|
| `CONNECTION_FAILED` | 초기 연결 실패 |
| `CONNECTION_LOST` | `maxReconnectAttempts` 초과 |
| `CONNECTION_TIMEOUT` | 연결 타임아웃 |
| `JWT_INVALID` | JWT 형식 오류 |
| `JWT_EXPIRED` | JWT 만료 |
| `JWT_PARSE_FAILED` | JWT payload 파싱 실패 |
| `UNAUTHORIZED` | 401 응답 |
| `API_ERROR` | REST API 일반 에러 |
| `API_TIMEOUT` | API 타임아웃 |
| `CHAT_ROOM_NOT_FOUND` | 존재하지 않는 채팅방 |
| `CHAT_MESSAGE_FAILED` | 메시지 전송 실패 |
| `CHAT_SUBSCRIPTION_FAILED` | 채팅방 구독 실패 |
| `MEDIA_ACCESS_DENIED` | 마이크/카메라 권한 거부 |
| `SCREEN_SHARE_DENIED` | 화면 공유 권한 거부 |
| `PEER_CONNECTION_FAILED` | P2P 연결 실패 |
| `ICE_CONNECTION_FAILED` | ICE 연결 실패 |
| `SIGNALING_FAILED` | 시그널링 실패 |
| `DEVICE_SWITCH_FAILED` | 디바이스 전환 실패 |
| `ENUMERATE_DEVICES_FAILED` | 디바이스 목록 조회 실패 |
| `CALL_ROOM_NOT_FOUND` | 존재하지 않는 통화방 |
| `INVALID_STATE` | 잘못된 상태 전이 |
| `UNKNOWN_ERROR` | 분류되지 않은 에러 |

상세 사용은 [connection.md](connection.md#재연결-정책) 참고.

---

## 파일 업로드 에러

`uploadFile` / `sendFileMessage` 가 throw 하는 에러의 `code`:

| `code` | 상황 | HTTP |
|---|---|---|
| `FILE_REQUIRED` | 파일이 비어 있음 / 누락 | 400 |
| `FILE_SIZE_EXCEEDED` | 카테고리 상한 초과 | 413 |
| `UNSUPPORTED_FILE_TYPE` | MIME 타입 화이트리스트 밖 | 400 |
| `UNSUPPORTED_EXTENSION` | 확장자 화이트리스트 밖 | 400 |
| `INVALID_MAGIC_NUMBER` | 내용과 선언 타입 불일치 (위조 차단) | 400 |
| `FILE_UPLOAD_FAILED` | S3 업로드 실패 | 500 |
| `METADATA_EXTRACT_FAILED` | FFmpeg / ImageIO 추출 실패 | 500 |

크기 상한: 이미지 10MB / 비디오 100MB / 오디오 20MB / 문서 20MB.

지원 확장자: `png jpg jpeg gif webp` `mp4 mov webm` `mp3 wav ogg m4a aac` `pdf doc docx xls xlsx ppt pptx zip`

---

## 채팅방 에러

| `code` | 상황 | HTTP |
|---|---|---|
| `PRIVATE_ROOM_PASSWORD_MISMATCH` | 비밀방 비밀번호 누락/불일치 | 401 |
| `REPLY_TARGET_NOT_FOUND` | 답글 원본 메시지가 같은 방에 없음 | 400 |
| 추방/차단 관련 | 본인 소유 검증 실패 | 403 |

---

## 입력 제약사항 (서버 검증과 동일)

위반 시 400 응답이 반환됩니다.

### 사용자

| API | 필드 | 제약 |
|---|---|---|
| `registerUser` (backend) | `userId` | 필수, max 255자 |
| `registerUser` (backend) | `nickname` | 필수, max 100자 |
| `registerUser` (backend) | `profileImageUrl` | 선택, max 500자 |
| `updateMyInfo` | `nickname` | max 100자 |
| `updateMyInfo` | `profileImageUrl` | max 500자 |
| `updateMyInfo` | `metadata` | 자유 형식 object (전체 교체) |
| `getUsers` | `size` | 1~100, 기본 50 |
| `searchUsers` | `keyword` | 필수, max 50자 |
| `searchUsers` | `limit` | 1~50, 기본 20 |

### 채팅방

| API | 필드 | 제약 |
|---|---|---|
| `createGroupRoom` | `roomName` | 필수, max 100자 |
| `createGroupRoom` | `description` | 선택, max 500자 |
| `createGroupRoom` | `invitedUserIds` | 선택, max 50명 |
| `createGroupRoom` | `roomType` | `'GROUP'` (기본) \| `'PRIVATE_GROUP'` |
| `createGroupRoom` | `password` | `PRIVATE_GROUP` 일 때 필수, 4~50자 |
| `createGroupRoom` | `messageRetentionHours` | 1~8760 (시간), null 이면 무제한 |
| `updateGroupRoom` | (모든 필드) | partial update, 위 `createGroupRoom` 과 동일 제약 |
| `joinGroupRoom` | `password` | `PRIVATE_GROUP` 최초/재입장 시 필수 |
| `getRooms` | `size` | 1~100, 기본 50 |
| `getRooms` | `type` | `'DIRECT'` \| `'GROUP'` (생략 시 전체) |
| `inviteToGroupRoom` | `userIds` | 내부 userId 배열 |

### 메시지

| API | 필드 | 제약 |
|---|---|---|
| `sendMessage` | `message` | `fileInfos` 가 비어있으면 필수, max 5000자 |
| `sendMessage` | `fileInfos` | `message` 가 비어있으면 필수, max 20개 |
| `sendMessage` | `separateFiles` | 기본 `true`. `false` 면 동일 타입 그룹핑 (`GALLERY`) |
| `sendMessage` | `replyToMessageId` | 답글 대상 메시지의 서버 `messageId` (같은 방 내) |
| `sendMessage` | (반환) | `{ duplicate, messages[] }` |
| `editMessage` | `message` | 필수, max 5000자 |
| `deleteMessage` | `deleteType` | `'ALL'` (기본) \| `'SELF'` |
| `getMessages` | `size` | 1~100, 기본 50 |

### 리액션

| API | 필드 | 제약 |
|---|---|---|
| `toggleReaction` | `emoji` | 이모지 문자 (예: `'👍'`, `'😂'`). 같은 이모지 재호출 시 해제, 다른 이모지 시 교체 |

### WebRTC

| API | 필드 | 제약 |
|---|---|---|
| `startCall` | `roomId` | 필수 |
| `startCall` | `isGroup` | 기본 `false` |
| `startCall` | `mediaConstraints` | 기본 `{ video: true, audio: true }` |
| `callUser` / `acceptCall` | `mediaConstraints` | 기본 `{ video: true, audio: true }` |
| `applyVideoConstraints` | `constraints` | `{ width, height, frameRate }` |
| `switchDevice` | `kind` | `'video'` \| `'audio'` |

### 푸시 알림

| API | 필드 | 제약 |
|---|---|---|
| `enablePushNotifications` | `firebaseConfig` | 선택. 기본은 TalkFlow 내장 (덮어써도 발송 안 됨) |
| `enablePushNotifications` | `vapidKey` | 선택. 기본은 TalkFlow 내장 |
| `enablePushNotifications` | `serviceWorkerPath` | 선택. 기본 `'/firebase-messaging-sw.js'` |
