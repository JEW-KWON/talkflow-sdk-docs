# 이벤트 레퍼런스

> 모든 이벤트는 `client.on(eventName, handler)` 형태로 구독합니다. 도메인별 가이드 (이벤트 처리 패턴) 는 각 도메인 문서 참고: [chat.md](chat.md), [push.md](push.md), [webrtc.md](webrtc.md), [connection.md](connection.md).

---

## 연결 이벤트

| 이벤트 | 페이로드 | 발생 시점 |
|---|---|---|
| `stateChange` | `{ state, prevState }` | 연결 상태 전이 |
| `connected` | — | WebSocket 연결 완료 |
| `disconnected` | — | 연결 종료 |
| `reconnecting` | `{ attempt }` | 재연결 시도 중 |
| `connectionError` | `Error` | 연결 실패 / 재시도 한계 초과 |
| `tokenSet` | `{ userId }` | `setToken()` / `connect(jwt)` 완료 |
| `loggedOut` | — | `logout()` 완료 |

상세 사용은 [connection.md](connection.md#연결-이벤트) 참고.

---

## 채팅 이벤트

| 이벤트 | 페이로드 | 발생 시점 | `eventType` |
|---|---|---|---|
| `chatMessage` | `{ roomId, message }` | 모든 메시지 이벤트 통합 (분기는 `message.eventType`) | (전체) |
| `newChatMessage` | `{ roomId, message }` | 상대방의 신규 메시지 (자기 자신 제외) | `MESSAGE_CREATED` |
| `messageUpdated` | `{ roomId, message }` | 메시지 내용 수정 | `MESSAGE_UPDATED` |
| `messageDeleted` | `{ roomId, message }` | "모두에게 삭제" | `MESSAGE_DELETED` |
| `reactionChanged` | `{ roomId, message }` | 이모지 리액션 토글 | `REACTION_CHANGED` |
| `linkPreviewAttached` | `{ roomId, message }` | OG 링크 미리보기 비동기 첨부 | `LINK_PREVIEW_ATTACHED` |
| `messageRead` | `{ roomId, messageId, remainingUnreadCount }` | 상대방이 내 메시지를 읽음 | — |
| `typing` | `{ roomId, userId, isTyping }` | 상대방 입력 중/중단 | — |
| `memberJoined` | `{ roomId, members[], participantCount }` | 채팅방 멤버 입장 | — |
| `memberLeft` | `{ roomId, members[], participantCount }` | 채팅방 멤버 퇴장 | — |
| `roomSubscribed` | `{ roomId }` | 채팅방 구독 완료 | — |
| `roomUnsubscribed` | `{ roomId }` | 채팅방 구독 해제 | — |

> **주의**: `chatMessage` 는 본인이 보낸 메시지도 수신됩니다 — `messageId` 기반 dedup 필요. `newChatMessage` 는 상대 메시지만.

상세 사용 (eventType 분기 vs 상태 필드 렌더 분리) 는 [chat.md](chat.md) 의 "이벤트 리스너" 섹션 참고.

---

## 채팅방 리스트 이벤트 (카톡 스타일)

`client.subscribeRoomList()` 호출 후 수신 가능. 상세 사용은 [chat.md](chat.md) "채팅방 리스트 실시간 업데이트" 섹션 참고.

| 이벤트 | 설명 | 주요 payload |
|---|---|---|
| `roomListSubscribed` | 리스트 구독 시작 | — |
| `roomListUnsubscribed` | 리스트 구독 해제 | — |
| `roomListUpdate` | 모든 리스트 이벤트 통합 (`eventType` 분기) | `eventType`, `roomId`, `actorId`, ... |
| `roomListMessage` | 새 메시지 수신 → 최상단 이동 | `roomId`, `actorId`, `unreadCountDelta`, `lastMessage`, `lastMessageAt` |
| `roomListCreated` | 새 방 생성 (1:1 or 그룹) | `roomId`, `actorId` (creator) |
| `roomListJoined` | 누군가 방 입장 | `roomId`, `actorId`, `members[]`, `activeParticipantCount` |
| `roomListLeft` | 누군가 방 퇴장 | `roomId`, `actorId`, `members[]`, `activeParticipantCount` |
| `roomListSelfLeft` | **본인이 나간 경우** (리스트 제거) | `roomId`, `actorId` (=currentUserId) |
| `roomListKicked` | 방장이 누군가를 단순 추방 | `roomId`, `actorId` (=방장), `members[]` |
| `roomListSelfKicked` | **본인이 추방됨** (리스트 제거 + 토스트) | `roomId`, `actorId` (=방장) |
| `roomListBanned` | 방장이 누군가를 영구 차단 | `roomId`, `actorId` (=방장), `members[]` |
| `roomListSelfBanned` | **본인이 영구 차단됨** | `roomId`, `actorId` (=방장) |
| `roomListRoomUpdated` | 방 메타 변경 | `roomId`, `actorId`, `room: RoomMeta` (snapshot) |
| `retentionCleanup` | 보관 기간 만료 → cutoffTime 이전 메시지 제거 | `roomId`, `cutoffTime` (epoch ms) |

---

## 푸시 이벤트

| 이벤트 | 페이로드 | 발생 시점 |
|---|---|---|
| `pushEnabled` | — | 푸시 활성화 성공 (FCM 토큰 + 서버 등록 완료) |
| `pushFailed` | `{ reason, error }` | 푸시 활성화 실패 — 사유 분류는 [errors.md](errors.md) |
| `pushNotification` | `{ title, body, data }` | 포그라운드 푸시 수신 (현재 방 / 다른 프로젝트 자동 suppress) |

상세 사용 (자동 활성화 vs 사용자 액션, 리스너 등록 타이밍) 은 [push.md](push.md) 참고.

---

## WebRTC 이벤트

| 이벤트 | 설명 |
|---|---|
| `localStreamStarted` | 로컬 스트림 시작 |
| `localStreamStopped` | 로컬 스트림 중지 |
| `remoteTrack` | 원격 트랙 수신 |
| `screenShareStarted` | 화면 공유 시작 |
| `screenShareEnded` | 화면 공유 종료 |
| `deviceChange` | 마이크/카메라 디바이스 변경 |
| `mediaStateChanged` | 비디오/오디오 on-off 변경 |
| `callStarted` | 통화 시작 |
| `callEnded` | 통화 종료 |
| `callRequested` | 통화 요청 완료 |
| `callAccepted` | 통화 수락됨 |
| `callRejected` | 통화 거절됨 |
| `callCancelled` | 통화 취소됨 |
| `callBusy` | 상대방이 통화 중 |
| `incomingCall` | 수신 통화 |
| `incomingCallWhileBusy` | 통화 중 다른 통화 수신 |
| `callInvitation` | 통화 초대 수신 |
| `userJoined` | 통화방 사용자 입장 |
| `userLeft` | 통화방 사용자 퇴장 |
| `participantLeft` | 참가자 퇴장 (통화 종료 등) |
| `participantMediaState` | 참가자의 미디어 상태 변경 |
| `peerConnected` | P2P 연결 성공 |
| `peerDisconnected` | P2P 연결 끊김 |
| `peerClosed` | P2P 연결 종료 |
| `webrtcError` | WebRTC 관련 에러 |

상세 사용은 [webrtc.md](webrtc.md) 참고.

---

## 채팅 이벤트 처리 가이드 (요약)

채팅 state 는 두 경로로 갱신됩니다:

1. **최초 조회 (REST)** — 방 입장 시 `getMessages` 로 과거 메시지 스냅샷
2. **실시간 갱신 (WebSocket)** — 방 구독 중 발생하는 신규/수정/삭제/리액션/OG 첨부

두 경로는 **같은 메시지 필드 구조**를 공유합니다. 다만 실시간 경로에만 `eventType` 이 있습니다.

### 역할 구분 (혼동의 핵심)

| 관심사 | 무엇을 쓰나 | 언제 |
|---|---|---|
| **실시간 이벤트 분기** (무슨 이벤트인지) | `eventType` | WebSocket 수신 시만 |
| **side effect** (알림/사운드/자동 읽음) | `eventType` | WebSocket 수신 시만 |
| **UI 렌더링** (화면에 뭘 그릴지) | **상태 필드** (`edited` / `deletedStatus` / `reactions` / `linkPreview`) | REST·실시간 **공통** |
| **state merge key** | `messageId` | 전부 |

> **한 줄 요약**: 이벤트 처리 = `eventType`, 화면 그리기 = 상태 필드. 두 개는 대체 관계가 아니라 **서로 다른 레이어**에서 쓰입니다.

### 메시지 페이로드 스키마

REST `getMessages` 응답과 WebSocket 이벤트 모두 동일한 구조 (REST 에는 `eventType` 없음).

| 필드 | 타입 | 설명 |
|---|---|---|
| `eventType` | `string?` | `MESSAGE_CREATED` / `MESSAGE_UPDATED` / `MESSAGE_DELETED` / `REACTION_CHANGED` / `LINK_PREVIEW_ATTACHED` (WebSocket 만) |
| `messageId` | `string` | 서버 발급 고유 ID — **merge key** |
| `roomId` | `string` | 채팅방 ID |
| `userId` | `string` | 발신자 내부 ID |
| `projectUserId` | `string` | 발신자 프로젝트 사용자 ID |
| `nickName` | `string` | 발신자 닉네임 |
| `profileUrl` | `string?` | 발신자 프로필 이미지 |
| `content` | `string?` | 메시지 본문. "모두에게 삭제" 시 `null` |
| `chatMessageType` | `string` | `TEXT` / `IMAGE` / `VIDEO` / `AUDIO` / `DOCUMENT` / `GALLERY` / `FILE` / `SYSTEM` |
| `chatType` | `string` | `DIRECT` / `GROUP` |
| `roomType` | `string` | 방 타입 |
| `sentAt` | `number` | 전송 시각 (epoch millis) |
| `unreadCount` | `number` | 발행 시점 안 읽은 사용자 수 |
| `fileMetaDataList` | `FileMetaData[]?` | 첨부 파일 배열. "모두에게 삭제" 시 `null` |
| `replyTo` | `object?` | 답글 원본 스냅샷 |
| `deletedStatus` | `string?` | `"DELETED"` — "모두에게 삭제" 상태 |
| `edited` | `boolean` | 수정 여부 |
| `editedAt` | `number?` | 수정 시각 (epoch millis) |
| `reactions` | `ReactionResponse[]?` | `[{ emoji, users: [{ userId, nickName, profileUrl }] }]` |
| `linkPreview` | `object?` | 링크 카드 — `{ url, title, description, imageUrl, siteName, type, previewSource }` |

### 권장 패턴 — 분기 이벤트 사용

```javascript
// 신규 메시지 — append + side effect
client.on('newChatMessage', ({ roomId, message }) => {
    appendMessage(roomId, message);
    if (roomId !== activeRoomId) {
        playNotificationSound();
        incrementBadge(roomId);
    }
});

// 수정/삭제/리액션/OG 첨부 — messageId 로 교체 (side effect 없음)
const replaceById = (roomId, message) => upsertMessage(roomId, message);
client.on('messageUpdated', ({ roomId, message }) => replaceById(roomId, message));
client.on('messageDeleted', ({ roomId, message }) => replaceById(roomId, message));
client.on('reactionChanged', ({ roomId, message }) => replaceById(roomId, message));
client.on('linkPreviewAttached', ({ roomId, message }) => replaceById(roomId, message));

// 읽음
client.on('messageRead', ({ roomId, messageId, remainingUnreadCount }) => {
    updateUnreadCount(roomId, messageId, remainingUnreadCount);
});
```

### 대안 — 통합 `chatMessage` 이벤트

모든 메시지 이벤트를 한 곳에서 분기하고 싶을 때:

```javascript
client.on('chatMessage', ({ roomId, message }) => {
    switch (message.eventType) {
        case 'MESSAGE_CREATED':  /* state.push + 알림 */ break;
        case 'MESSAGE_UPDATED':
        case 'MESSAGE_DELETED':
        case 'REACTION_CHANGED':
        case 'LINK_PREVIEW_ATTACHED':
            /* state 교체 */
            break;
    }
});
```

> ⚠️ `chatMessage` 는 **본인이 보낸 메시지도 수신**됩니다. `sendMessage()` 응답으로 이미 optimistic render 했다면 `messageId` 기반 dedup/upsert 가 필수.

### OG 자동 첨부 타이밍

URL 이 포함된 메시지는 **두 번** 이벤트가 옵니다:

```
t = 0       ─→  newChatMessage       (linkPreview === undefined)
                → state.push, 본문만 렌더
t ≈ 0.5~3s  ─→  linkPreviewAttached  (linkPreview = { title, ... })
                → state 교체, 기존 메시지에 카드 추가 렌더
```

OG 파싱 실패 시 도메인 + favicon 기반 최소 카드 (`previewSource: 'FAVICON_FALLBACK'`) 가 붙을 수 있습니다. 안전하지 않은 URL (localhost, 사설 IP 등) 에는 `linkPreviewAttached` 가 발행되지 않습니다.

---

## 메시지 보관 기간 자동 정리

```javascript
client.on('retentionCleanup', ({ roomId, cutoffTime }) => {
    // cutoffTime(epoch ms) 이전에 전송된 메시지를 UI에서 제거
    messages = messages.filter(msg => msg.roomId !== roomId || msg.sentAt >= cutoffTime);
    renderMessages();
});
```

`messageRetentionHours` 가 설정된 채팅방에서, 서버가 5분 간격으로 정리 이벤트를 push 합니다.

---

## 방 메타 동기화 (`roomListRoomUpdated`)

방장이 `updateGroupRoom` / `pinMessage` / `unpinMessage` 호출 시 저장된 최신 메타 snapshot 이 함께 내려옵니다 — 재조회 불필요.

```javascript
client.on('roomListRoomUpdated', ({ roomId, actorId, room }) => {
    const local = roomsById.get(roomId);
    if (!local || !room) return;
    Object.assign(local, room);
    renderRoom(local);
});
```

`room` 페이로드 필드: `roomName`, `description`, `messageRetentionHours`, `anyoneCanInvite`, `pinnedMessageId`, `roomType`. `passwordHash` 는 보안상 미포함.
