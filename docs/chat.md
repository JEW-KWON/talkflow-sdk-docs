# 채팅

> 채팅방 생성/관리, 메시지 전송, 파일 업로드, 답글, 리액션, 핀, 타이핑, 채팅방 리스트 실시간 갱신까지. 권한 lifecycle 은 [push.md](push.md), 연결 관리는 [connection.md](connection.md) 참고.

---

## 채팅방 관리

```javascript
// 내 채팅방 목록 조회
const rooms = await client.getRooms({ size: 20 });

// 그룹 채팅방만 조회
const groupRooms = await client.getRooms({ type: 'GROUP' });

// 채팅방 입장 — 권장 진입 경로 (subscribe → setActive → getRoom 을 race-free 순서로 자동 수행)
const roomDetail = await client.enterRoom('room-id');
// { room: { id, roomName, ... }, messages: [...] }
//
// ⚠️ getRoom() 만 단독 호출은 권장하지 않습니다.
//   - subscribe 가 getRoom 보다 나중에 실행되면 서버의 "방 입장 시 read 이벤트" 가 유실되어
//     상대방 화면의 unread 표시("1")가 영구 고착될 수 있습니다.
//   - 세밀한 제어가 필요한 경우에만 getRoom / subscribeRoom / setActiveRoom 을 수동 호출하세요.

// 채팅방 정보만 조회 (입장 처리 없이 — 미리보기/권한 체크용)
const roomInfo = await client.getRoomInfo('room-id');

// 1:1 채팅방 생성/조회 (friendId = 상대방의 내부 userId)
const room = await client.createOneToOneRoom('friend-user-id');

// 공개 그룹 채팅방 생성 (invitedUserIds = 내부 userId 배열)
const groupRoom = await client.createGroupRoom({
    roomName: '그룹 채팅방',                      // 필수, max 100자
    description: '채팅방 설명',                    // 선택, max 500자
    invitedUserIds: ['user-id-1', 'user-id-2'], // 선택, 내부 userId, max 50명
    roomType: 'GROUP'                            // 선택, 기본값 'GROUP'
});

// 비밀 그룹 채팅방 생성 (PRIVATE_GROUP)
// - 입장 시 비밀번호 필요 (최초 입장 + 나갔다 재입장 시)
// - 비밀번호는 서버에서 bcrypt 해시로 저장 (평문 저장 X)
import { ChatRoomType } from '@talkflow/sdk';
const privateRoom = await client.createGroupRoom({
    roomName: '비공개 회의실',
    description: '프로젝트 A 팀 전용',
    invitedUserIds: ['user-id-1'],
    roomType: ChatRoomType.PRIVATE_GROUP,        // 'PRIVATE_GROUP'
    password: 'secret1234'                       // 필수, 4~50자
});

// 공개 그룹 채팅방 참여
await client.joinGroupRoom('room-id');

// 비밀 그룹 채팅방 참여 (두 번째 인자로 비밀번호 전달)
await client.joinGroupRoom('room-id', 'secret1234');
// - 이미 active 참가자인 경우 비밀번호 없이도 통과 (서버 fast path)
// - 나갔다 재입장 시에는 비밀번호 재요구 (엄격 정책)
// - 비밀번호 누락/불일치 시 401 PRIVATE_ROOM_PASSWORD_MISMATCH

// 메시지 보관 기간 설정 — 그룹 채팅방 생성 시 (선택)
// 설정 시 보관 기간 이전 메시지는 조회되지 않음 (삭제 아님, 필터링만)
// 보관 기간 변경 시 즉시 반영 (업그레이드 시 과거 대화 열람 가능)
const tempRoom = await client.createGroupRoom({
    roomName: '24시간 임시 회의실',
    invitedUserIds: ['user-1'],
    messageRetentionHours: 24       // 1~8760 (1시간~1년). 미설정 시 무제한.
});

// 7일 보관 비밀방
const weekRoom = await client.createGroupRoom({
    roomName: '주간 회의',
    invitedUserIds: ['user-1', 'user-2'],
    roomType: 'PRIVATE_GROUP',
    password: 'secret1234',
    messageRetentionHours: 168      // 7일 = 168시간
});

// --- 아래는 수동 제어가 필요한 경우에만 사용 — 일반 UI 에선 enterRoom 하나로 충분 ---

// 채팅방 구독 (실시간 메시지 수신)
await client.subscribeRoom(room.data.id);

// 현재 보고 있는 방 설정 → 이 방의 메시지만 자동 읽음 처리
client.setActiveRoom(room.data.id);

// 다른 방이나 리스트 화면으로 이동 시 → 자동 읽음 처리 중단
client.clearActiveRoom();

// 채팅방 구독 해제 (참가자 상태는 유지, 실시간 수신만 중단)
client.unsubscribeRoom(room.data.id);

// 채팅방 나가기 (참가자에서 제거 + 자동 구독 해제)
await client.leaveRoom('room-id');

// 참가 가능한 그룹 채팅방 조회
const availableRooms = await client.getAvailableGroupRooms();

// 모든 그룹 채팅방 조회
const allGroupRooms = await client.getAllGroupRooms();

// 구독 중인 채팅방 목록
const subscribedRooms = client.getSubscribedRooms();

// 특정 채팅방 구독 여부 확인
const isSubscribed = client.isSubscribed('room-id');

// 모든 채팅방 구독 해제
client.unsubscribeAllRooms();
```

### 메시지 전송

> **멱등성 설계**: SDK 가 요청마다 UUID 를 자동 생성하여 서버에 전송합니다. 호출자는 `messageId` 를 지정하지 **않습니다**. 같은 UUID 의 재시도는 서버에서 기존 결과를 그대로 반환합니다 (`duplicate: true`).
>
> **파일 분리 (`separateFiles: true`)**: 한 요청이 N 개의 메시지로 저장될 수 있습니다. 각 메시지는 **서버가 부여한 고유 `messageId`** 를 가지며, 응답의 `messages` 배열에 담겨 돌아옵니다. 답글/삭제/리액션은 이 서버 발급 `messageId` 로 수행해야 합니다.

#### `sendMessage(roomId, data)` 파라미터

| 필드 | 타입 | 필수 | 기본값 | 설명 |
|---|---|---|---|---|
| `message` | `string` | △ | - | 텍스트 본문. **`message` 또는 `fileInfos` 중 하나는 반드시 있어야 함**. max **5000자**. |
| `fileInfos` | `FileInfo[]` | △ | `[]` | 첨부 파일 메타데이터 배열. max **20개**. |
| `separateFiles` | `boolean` | ❌ | `true` | 파일 분리 전송 여부. 아래 [separateFiles 동작](#separatefiles-동작-방식) 참고. |
| `replyToMessageId` | `string` | ❌ | - | 답글 대상 원본 메시지의 서버 `messageId`. 지정 시 서버가 원본 snapshot 을 생성하여 박제. |

#### 응답 형식

```js
{
    duplicate: false,         // 재시도로 인한 멱등 히트면 true
    messages: [
        {
            messageId: 'srv-uuid-1',  // 서버가 부여한 고유 ID — 답글/삭제/리액션에 사용
            roomId: '...',
            userId: '...',
            content: '...',
            chatMessageType: 'TEXT',
            sentAt: '...',
            /* ... */
        },
        /* 파일 분리 시 파일마다 추가 row */
    ]
}
```

```javascript
// 간편 텍스트 메시지 전송
const { messages } = await client.sendTextMessage('room-id', '안녕하세요!');
console.log(messages[0].messageId);   // 서버 발급 ID

// 상세 메시지 전송 — messageId 는 SDK 가 내부에서 생성하므로 전달 금지
const result = await client.sendMessage('room-id', {
    message: '안녕하세요!'
});
if (result.duplicate) {
    console.log('이미 처리된 요청 — 기존 결과 반환');
}

// 파일 첨부 메시지 전송
const { messages } = await client.sendMessage('room-id', {
    message: '이미지입니다',
    fileInfos: [{
        fileName: 'image.jpg',
        fileUrl: 'https://...',
        fileSize: 1024,
        fileType: 'image/jpeg'
    }]
});

// 답글 전송 — 간편 버전
// 원본 메시지의 서버 messageId 를 지정하면 서버가 snapshot 을 생성해서 저장
// (원본 발신자 닉네임, 내용 미리보기, 타입 등이 자동으로 박제됨)
await client.sendReply('room-id', '네 동감이에요', 'original-srv-msg-id');

// 답글 전송 — 상세 버전 (파일 첨부 답글 등)
await client.sendMessage('room-id', {
    message: '사진으로 답할게요',
    fileInfos: [{ fileName: 'photo.jpg', fileUrl: '...', fileSize: 2048, fileType: 'image/jpeg' }],
    replyToMessageId: 'original-srv-msg-id'
});
```

#### `separateFiles` 동작 방식

여러 파일을 한 번에 전송할 때 **서버가 어떻게 메시지를 만들 것인지** 를 결정하는 옵션입니다. 카카오톡 스타일 갤러리 UX 와 인스타그램 스타일 묶음 UX 사이의 선택 지점입니다.

| 값 | 동작 | 결과 메시지 수 | 메시지 타입 |
|---|---|---|---|
| `true` (기본) | 파일 1개당 메시지 1개로 **개별 전송** | 파일 개수만큼 N개 | 각 파일 타입 (`IMAGE`, `VIDEO`, ...) |
| `false` | **타입별로 묶어** 그룹 메시지로 전송 | 사용된 타입 개수만큼 1~M개 | 단일 파일이면 해당 타입, 여러 개면 `GALLERY` |

서버는 MIME 타입 기반으로 파일을 분류합니다 (`image/*` → `IMAGE`, `video/*` → `VIDEO`, `audio/*` → `AUDIO`, MIME 에 `pdf` 또는 `document` 포함 → `DOCUMENT`, 그 외 → `FILE`).

```javascript
// 케이스 1: separateFiles=true (기본) — 각 파일이 개별 메시지
// → 채팅방에 메시지 3개 생성: IMAGE, IMAGE, VIDEO
// → 응답 messages 배열에 3개 원소 (각각 고유 서버 messageId)
await client.sendMessage('room-id', {
    fileInfos: [
        { fileName: '1.jpg', fileType: 'image/jpeg', fileUrl: '...', fileSize: 1024 },
        { fileName: '2.jpg', fileType: 'image/jpeg', fileUrl: '...', fileSize: 2048 },
        { fileName: 'clip.mp4', fileType: 'video/mp4', fileUrl: '...', fileSize: 9999 }
    ]
    // separateFiles: true (생략 시 기본값)
});

// 케이스 2: separateFiles=false — 타입별 그룹핑
// → 채팅방에 메시지 2개 생성:
//    1. GALLERY (이미지 2개 묶음)
//    2. VIDEO (비디오 1개)
await client.sendMessage('room-id', {
    fileInfos: [
        { fileName: '1.jpg', fileType: 'image/jpeg', fileUrl: '...', fileSize: 1024 },
        { fileName: '2.jpg', fileType: 'image/jpeg', fileUrl: '...', fileSize: 2048 },
        { fileName: 'clip.mp4', fileType: 'video/mp4', fileUrl: '...', fileSize: 9999 }
    ],
    separateFiles: false
});
```

> **언제 어떤 값을 쓸까?**
> - **카톡 스타일** (사진 여러 장을 따로따로 보여줌, 가장 흔한 UX) → `true` (기본)
> - **인스타 캐러셀 스타일** (여러 장을 1개의 갤러리 카드로 묶어서 보여줌) → `false`
> - 단일 파일만 보낼 때는 두 값의 결과가 동일합니다.

#### Optimistic UI 사용 (`*Optimistic` 시리즈)

실시간 채팅 UI 처럼 **전송 요청 즉시 화면에 메시지를 그리고**, 응답이 도착하면 같은 자리에서 서버 메시지로 교체하는 패턴이 필요할 때 사용합니다. 봇/배치/단순 폼 처럼 응답을 기다린 뒤에 그려도 되는 케이스라면 일반 `sendMessage` 가 더 단순합니다.

**핵심 원리**: SDK 가 호출 즉시 `baseMessageId` (UUID) 와 응답 `messages` 배열과 1-1 매칭되는 예측 `messageIds` 를 동기 반환합니다. 같은 ID 를 placeholder 에 박아 두고, 응답이 오면 같은 ID 로 교체하면 됩니다.

| 메서드 | 일반 버전 | 반환 |
|---|---|---|
| `sendMessageOptimistic(roomId, data)` | `sendMessage` | `{ baseMessageId, messageIds, promise }` |
| `sendTextMessageOptimistic(roomId, message)` | `sendTextMessage` | 동일 |
| `sendReplyOptimistic(roomId, message, replyToMessageId)` | `sendReply` | 동일 |
| `sendFileMessageOptimistic(roomId, files, options)` | `sendFileMessage` | 동일 |

##### 반환 핸들 형태

```typescript
interface OptimisticSendMessageHandle {
    baseMessageId: string;                            // SDK 가 생성한 base UUID
    messageIds: string[];                             // 응답 messages 와 같은 순서/길이의 예측 ID 배열
    promise: Promise<OptimisticSendMessageResult>;    // SendMessageResult + optimistic 메타데이터
}

interface OptimisticSendMessageResult extends SendMessageResult {
    optimistic: {
        predictedMessageIds: string[];   // SDK 가 호출 시점 예측한 ID
        actualMessageIds: string[];      // 서버 응답의 실제 ID
        predictionMatched: boolean;      // 길이 + 값/순서 모두 일치 여부 — false 면 drift fallback 필요
    };
}
```

`messageIds` 가 어떻게 만들어지는지는 [위 separateFiles 동작](#separatefiles-동작-방식) 의 분류 규칙을 따릅니다:

| 입력 | `messageIds` |
|---|---|
| 텍스트만 | `[base]` |
| 파일 1개 (text 없음) | `[base]` |
| 텍스트 + 파일 1개 | `[base, base#0]` |
| `separateFiles=true` + N파일 (text 없음) | `[base#0, ..., base#(N-1)]` |
| `separateFiles=true` + N파일 + text | `[base, base#0, ..., base#(N-1)]` |
| `separateFiles=false` + 동질 N파일 (text 없음) | `[base]` (GALLERY 1건) |
| `separateFiles=false` + K타입 혼재 N파일 | `[base#0, ..., base#(K-1)]` 또는 text 포함 시 `[base, base#0, ..., base#(K-1)]` |

##### 텍스트 메시지

```javascript
const { baseMessageId, promise } = client.sendTextMessageOptimistic('room-id', '안녕하세요!');

// 즉시 placeholder 렌더 — 같은 ID 로 박아둔다
appendMessage({
    messageId: baseMessageId,
    content: '안녕하세요!',
    status: 'sending'
});

try {
    const { messages } = await promise;
    // 서버가 같은 base messageId 로 저장했으므로 1-1 교체
    replaceMessage(baseMessageId, messages[0]);
} catch (error) {
    markMessageFailed(baseMessageId, error);
}
```

##### 파일 메시지 (단일/다중)

```javascript
const { messageIds, promise } = client.sendFileMessageOptimistic('room-id', files, {
    message: '사진 보냅니다',
    // onUploadProgress 의 fileIndex 는 입력 files 배열 인덱스. messageIds 와 1-1 매핑이 아님 — 아래 주의 참고
    onUploadProgress: ({ fileIndex, percent }) => updateFileProgress(fileIndex, percent)
});

// 예측된 N개 placeholder 를 미리 그린다
messageIds.forEach((id) => appendMessage({
    messageId: id,
    status: 'uploading'
}));

try {
    const result = await promise;
    if (result.optimistic.predictionMatched) {
        // 정상 — 1-1 교체
        result.messages.forEach(m => replaceMessage(m.messageId, m));
    } else {
        // Drift — placeholder 모두 제거 후 서버 메시지로 재구성
        messageIds.forEach(removeMessage);
        result.messages.forEach(appendMessage);
    }
} catch (error) {
    messageIds.forEach(id => markMessageFailed(id, error));
}
```

> ⚠️ **`onUploadProgress` 의 `fileIndex` ↔ `messageIds` 매핑 주의**
> - `fileIndex` 는 호출 시 넘긴 입력 `files` 배열의 인덱스 (0 ~ files.length-1) 입니다.
> - `messageIds` 는 서버 저장 순서 (텍스트 우선 + suffix `#N`) 라 **1-1 매핑이 아닙니다**:
>   - 텍스트가 함께 있으면 `messageIds[0]` 이 텍스트, 파일은 `messageIds[1+fileIndex]` 부터
>   - `separateFiles=false` 면 여러 파일이 한 messageId 로 묶이므로 N개 fileIndex → 1개 messageId 인 경우 발생
> - 진행률은 가급적 **파일 단위로 보여주는 UI** (`updateFileProgress(fileIndex, percent)`) 를 권장합니다.
>   placeholder 메시지 단위 진행률이 꼭 필요하면 `_predictGroupCount` 의 그룹화 규칙을 호출자가 직접 mirror 해서 `fileIndex → messageId` 매핑을 짜야 합니다.

##### 답글

```javascript
const { baseMessageId, promise } = client.sendReplyOptimistic(
    'room-id',
    '네 동감이에요',
    'original-srv-msg-id'
);
appendMessage({ messageId: baseMessageId, content: '네 동감이에요', status: 'sending' });
const { messages } = await promise;
replaceMessage(baseMessageId, messages[0]);
```

##### ⚠️ Drift 방어 — `result.optimistic` 으로 mismatch 감지

`messageIds` 예측은 서버의 파일 분류 규칙 (MIME → IMAGE/VIDEO/AUDIO/DOCUMENT/FILE) 을 SDK 가 mirror 하여 계산합니다. **서버가 분류 규칙을 변경**한 경우 (예: 새 타입 추가) 예측이 어긋날 수 있습니다.

resolve 된 결과에는 항상 **`optimistic` 메타데이터** 가 첨부되어 호출자가 프로그래밍적으로 drift 를 감지할 수 있습니다:

```typescript
interface OptimisticSendMessageResult extends SendMessageResult {
    optimistic: {
        predictedMessageIds: string[];   // SDK 가 호출 시점 예측한 ID
        actualMessageIds: string[];      // 서버 응답의 실제 ID
        predictionMatched: boolean;      // 길이 + 값/순서 모두 일치 여부
    };
}
```

mismatch 시 SDK 가 다음 형태의 **warn 로그**도 남깁니다:
```
[ChatClient] Optimistic messageId prediction mismatch — server may have changed grouping rules.
             Use result.optimistic.actualMessageIds to reconcile.
  predicted: ['<uuid>#0', '<uuid>#1']
  actual:    ['<uuid>#0', '<uuid>#1', '<uuid>#2']
```

권장 패턴 — `predictionMatched` 기준 분기:

```javascript
const { messageIds, promise } = client.sendFileMessageOptimistic(...);
messageIds.forEach(id => appendPlaceholder(id, ...));

const result = await promise;
if (result.optimistic.predictionMatched) {
    // 정상 — 1-1 ID 일치, 안전하게 교체
    result.messages.forEach(m => replaceMessage(m.messageId, m));
} else {
    // drift — placeholder 전체 제거 후 actualMessageIds 기준 재구성
    messageIds.forEach(removeMessage);
    result.messages.forEach(appendMessage);
}
```

> 길이만 비교 (`messages.length !== messageIds.length`) 하면 **길이는 같지만 ID 값/순서가 다른 drift** 를 놓칩니다. 반드시 `result.optimistic.predictionMatched` 를 사용하세요.

##### 입력 검증 타이밍

`sendFileMessageOptimistic` 의 빈 배열 / `MAX_FILES_PER_MESSAGE` (20) 초과 검증은 **동기 throw** 됩니다. placeholder 가 그려지기 전에 호출자가 즉시 catch 할 수 있습니다.

```javascript
try {
    const handle = client.sendFileMessageOptimistic('room-id', tooManyFiles);
    // ↑ throw 즉시 발생 — 아래 코드 실행 안 됨
} catch (e) {
    showToast(e.message);
}
```

#### 답글 응답 구조

답글 메시지를 수신하면 `replyTo` 필드에 원본 정보 snapshot 이 포함됩니다:

```javascript
// 텍스트 원글에 답글
{
    messageId: 'msg-2',
    userId: 'me-id',
    nickName: '나',
    content: '네 동감이에요',
    chatMessageType: 'TEXT',
    sentAt: '2026-04-10T14:30:00',
    replyTo: {                              // 일반 메시지면 null
        messageId: 'msg-1',                 // 원본 ID (스크롤 이동용)
        senderId: 'friend-id',
        senderName: '홍길동',                // 원본 발신자 (snapshot)
        contentPreview: '안녕하세요 반갑습니다', // TEXT 은 앞 100자
        messageType: 'TEXT',
        sentAt: '2026-04-10T14:25:00',
        fileUrl: null                       // 텍스트 메시지는 null
    }
}

// 이미지 원글에 답글 (카톡 UX — 썸네일 미리보기)
{
    messageId: 'msg-3',
    content: '와 멋있네요',
    chatMessageType: 'TEXT',
    replyTo: {
        messageId: 'msg-2',
        senderName: '홍길동',
        contentPreview: '사진',              // 파일 타입 라벨
        messageType: 'IMAGE',
        sentAt: '2026-04-10T14:26:00',
        fileUrl: 'https://cdn.example.com/images/abc.jpg'  // ← 썸네일 표시용
    }
}

// 클라이언트 렌더링 예시
chatClient.on('message', (event) => {
    const msg = event.message;
    if (!msg.replyTo) {
        renderNormalMessage(msg);
        return;
    }

    // 답글 UI
    const reply = msg.replyTo;
    const replyBlock = document.createElement('div');
    replyBlock.className = 'reply-block';
    replyBlock.onclick = () => scrollToMessage(reply.messageId);

    // 헤더: "XX에게 답장"
    replyBlock.innerHTML = `<div class="reply-header">${reply.senderName}에게 답장</div>`;

    // 본문: 썸네일(있으면) + 프리뷰 텍스트
    if (reply.fileUrl && reply.messageType === 'IMAGE') {
        replyBlock.innerHTML += `
            <div class="reply-body">
                <img src="${reply.fileUrl}" class="reply-thumbnail" alt="사진" />
                <span>${reply.contentPreview}</span>
            </div>`;
    } else if (reply.fileUrl && reply.messageType === 'VIDEO') {
        replyBlock.innerHTML += `
            <div class="reply-body">
                <video src="${reply.fileUrl}" class="reply-thumbnail" muted />
                <span>🎥 ${reply.contentPreview}</span>
            </div>`;
    } else if (reply.messageType === 'DOCUMENT' || reply.messageType === 'FILE') {
        replyBlock.innerHTML += `<div class="reply-body">📎 ${reply.contentPreview}</div>`;
    } else {
        // TEXT
        replyBlock.innerHTML += `<div class="reply-body">${reply.contentPreview}</div>`;
    }

    // 답글 본문
    const content = document.createElement('div');
    content.textContent = msg.content;

    // 조립
    appendMessage(replyBlock, content);
});
```

| `replyTo.messageType` | `contentPreview` | `fileUrl` | UI 힌트 |
|---|---|---|---|
| `TEXT` | 본문 앞 100자 | `null` | 텍스트만 |
| `IMAGE` | `"사진"` / `"사진 N장"` | 첫 이미지 URL | 작은 썸네일 이미지 |
| `VIDEO` | `"동영상"` | 비디오 URL | 비디오 포스터 / 아이콘 |
| `AUDIO` | `"음성 메시지"` | 오디오 URL | 🎤 아이콘 + 라벨 |
| `DOCUMENT` / `FILE` | `"문서"` / `"파일"` | 파일 URL | 📎 아이콘 + 라벨 |
| `GALLERY` | `"N개의 파일"` | 첫 파일 URL | 대표 썸네일 |

> **주의**: 원본 메시지가 같은 방에 존재하지 않으면 서버가 `400 REPLY_TARGET_NOT_FOUND` 를 반환합니다.
> `replyToMessageId` 에는 **서버 발급 `messageId`** (= `sendMessage` 응답의 `messages[i].messageId` 또는 수신 이벤트의 `message.messageId`) 를 그대로 전달하세요. 클라이언트가 만든 값은 존재하지 않습니다.


### 파일 업로드

SDK 자체가 **업로드 인프라** 를 제공합니다. 고객사가 별도 스토리지 서버를 운영할 필요 없이 `client.uploadFile(...)` / `client.sendFileMessage(...)` 한 번 호출로 업로드 + 메타데이터 추출(이미지/비디오 크기, 영상 duration, 썸네일 등) + 메시지 전송이 끝납니다.

> **기존 방식(외부 업로드 후 `fileInfos` 직접 구성)도 그대로 동작합니다.** SDK 업로드 기능은 선택이며 기존 연동을 깨지 않습니다.

#### API 요약

| 메서드 | 레벨 | 용도 |
|---|---|---|
| `client.uploadFile(roomId, file, options)` | Low-level | 업로드만. `FileMetaData` 반환 → `sendMessage` 의 `fileInfos` 에 넣어 수동 전송. |
| `client.sendFileMessage(roomId, files, options)` | High-level | 업로드 + 메시지 전송 통합. 단일 파일 또는 파일 배열. |
| `client.sendMessage(roomId, { fileInfos })` | 기존 | 외부에서 업로드해 받은 메타를 직접 전송 (변경 없음). |

#### 서버 처리 (참고)

파일이 업로드되면 서버는:

1. 방 참가자 권한 검증 — 비참가자 차단 (403 `AccessDeniedException`)
2. 카테고리 판별 — `image/` / `video/` / `audio/` / `pdf|doc|xls|ppt|zip` 계열 화이트리스트
3. 크기 상한 — **이미지 10MB / 비디오 100MB / 오디오 20MB / 문서 20MB**
4. 매직넘버 검증 — 확장자 위조 차단
5. 메타 추출 — EXIF/rotation 반영 width/height, 비디오 duration, **썸네일 JPG 자동 생성 (이미지/비디오/문서)**
6. S3 업로드 — `{projectId}/{roomId}/files/{uuid}.ext` 경로로 격리
7. `FileMetaData` 반환

지원 확장자: `png jpg jpeg gif webp` `mp4 mov webm` `mp3 wav ogg m4a aac` `pdf doc docx xls xlsx ppt pptx zip`

#### 이미지 썸네일 (자동 생성)

이미지 업로드 시 서버가 **최대 변 300px JPEG 썸네일** 을 자동 생성하여 `imageInfo.thumbnailUrl` 에 담아 돌려줍니다. 리스트/말풍선 프리뷰에서 원본(수 MB) 을 로드하지 않아 렌더 성능이 크게 개선됩니다.

```javascript
// 썸네일 우선, 없으면 원본 fallback — null 체크 필수
const previewUrl = message.fileMetaDataList[0].imageInfo?.thumbnailUrl
                ?? message.fileMetaDataList[0].fileUrl;

<img src={previewUrl} loading="lazy" />

// 전체보기(클릭 시) 는 항상 원본
<img src={message.fileMetaDataList[0].fileUrl} />
```

**썸네일 생성 스펙**:
- 최대 변 **300px**, 비율 유지
- **JPEG 품질 85%**
- **EXIF orientation 픽셀 회전 적용** — 세로 촬영 사진이 누워보이지 않음
- **알파 채널 → 흰 배경 합성** — 투명 PNG/GIF/WEBP 가 검게 보이지 않음

**실패 허용 (fallback 필수)**: 아래 케이스에서 `thumbnailUrl = null`. 원본 업로드는 성공:
- 40MP(≈7300×5400) 초과 초고해상도 → 메모리 보호 차원에서 스킵
- 서버 동시 업로드 피크 시 썸네일 생성 대기 타임아웃 (2초)
- 디코드/인코드 예외 (손상 파일 등)
- **배포 이전에 업로드된 과거 이미지** — 신규 업로드부터 썸네일 제공

푸시 알림 이미지 미리보기도 자동으로 이 썸네일을 사용합니다 (`imageInfo.thumbnailUrl ?? fileUrl`).

#### `uploadFile(roomId, file, options)` — Low-level

```javascript
const meta = await client.uploadFile('room-id', fileInput.files[0], {
    onProgress: ({ loaded, total, percent }) => {
        console.log(`${percent}% (${loaded}/${total} bytes)`);
    }
});

// 반환된 meta 는 FileMetaData 구조 — fileInfos 에 그대로 사용 가능
await client.sendMessage('room-id', {
    fileInfos: [meta],
    message: '첨부합니다'
});
```

**언제 Low-level 을 쓰나**:
- 업로드 완료 후 **프리뷰 먼저 표시** → 사용자가 전송 버튼 클릭 시 메시지 전송
- 업로드만 하고 나중에 메시지로 조합
- 진행률/취소 UX 를 세밀하게 제어

#### `sendFileMessage(roomId, files, options)` — High-level

```javascript
// 단일 파일
await client.sendFileMessage('room-id', file, {
    message: '첨부합니다',
    onUploadProgress: ({ percent }) => updateBar(percent)
});

// 다중 파일 (병렬 업로드)
await client.sendFileMessage('room-id', [file1, file2, file3], {
    message: '여러 파일',
    onUploadProgress: ({ fileIndex, percent }) => {
        // 파일별 별도 프로그레스 바
        updateBar(fileIndex, percent);
    }
});
```

> 한 메시지에 첨부 가능한 파일은 최대 **20개** 입니다. SDK 가 업로드 전에 선검증하여 초과 시 즉시 에러를 반환합니다.

#### `options` 전체 파라미터

| 필드 | 타입 | 설명 |
|---|---|---|
| `onProgress` / `onUploadProgress` | `(e) => void` | `e = { loaded, total, percent, fileIndex? }`. `fileIndex` 는 다중 파일에서 0부터 시작. |
| `signal` | `AbortSignal` | 업로드 취소. 여러 파일 동시 업로드 시 모든 업로드에 전파. |
| `message` | `string` | (sendFileMessage) 함께 보낼 텍스트 본문. |
| `separateFiles` | `boolean` | (sendFileMessage) 파일별 개별 메시지 분리 여부 — 위 [separateFiles 동작](#separatefiles-동작-방식) 참고. |
| `replyToMessageId` | `string` | (sendFileMessage) 답글 대상 원본 메시지의 서버 `messageId`. |
| `metadata` | `object \| Array<object \| null>` | (sendFileMessage) 파일에 첨부할 opaque pass-through 데이터. 단일 객체는 broadcast, 배열은 index 별 매핑. 자세한 내용 [파일 커스텀 metadata](#파일-커스텀-metadata-pass-through) 참고. |

#### 진행률 콜백 페이로드

```typescript
{
    loaded: number;     // 현재까지 업로드된 바이트
    total: number;      // 전체 바이트
    percent: number;    // 0~100 (반올림 정수)
    fileIndex?: number; // 다중 파일에서 인덱스 (0부터). 단일 파일은 0.
}
```

#### 취소 (AbortController)

```javascript
const controller = new AbortController();

cancelButton.onclick = () => controller.abort();

try {
    await client.sendFileMessage('room-id', file, {
        signal: controller.signal,
        onUploadProgress: ({ percent }) => updateBar(percent)
    });
} catch (error) {
    if (error.message === 'Upload cancelled') {
        // 사용자가 취소한 경우
    } else {
        // 기타 실패 (네트워크, 서버 에러 등)
    }
}
```

#### 실패 처리

- **한 파일이라도 실패하면** `sendFileMessage` 는 전체 reject 됩니다. 다른 파일이 먼저 S3 에 올라갔다면 고아 객체로 남을 수 있으며, 스토리지 라이프사이클 정책으로 주기 정리됩니다.
- 업로드 성공 후 메시지 전송만 실패한 경우도 동일 — 재시도는 고객사 판단.

#### 주요 에러 코드

| code | 상황 |
|---|---|
| `FILE_REQUIRED` | 파일이 비어 있음 / 누락 |
| `FILE_SIZE_EXCEEDED` | 카테고리 상한 초과 (413) |
| `UNSUPPORTED_FILE_TYPE` / `UNSUPPORTED_EXTENSION` | 화이트리스트 밖 타입/확장자 |
| `INVALID_MAGIC_NUMBER` | 내용과 선언 타입 불일치 (위조 차단) |
| `FILE_UPLOAD_FAILED` | S3 업로드 실패 |
| `METADATA_EXTRACT_FAILED` | FFmpeg/ImageIO 추출 실패 |

#### 파일 커스텀 metadata (pass-through)

스티커 / 커스텀 첨부 타입 / 렌더링 힌트처럼 **서버가 의미를 몰라도 되는 값**을 파일에 붙여 왕복시킬 수 있습니다. 서버는 저장 / 응답 / WebSocket 이벤트로 그대로 돌려주기만 하며 해석하지 않습니다.

| 입력 위치 | 형태 | 동작 |
|---|---|---|
| `FileMetaData.metadata` (low-level) | 객체 | 해당 파일에 metadata 저장 |
| `sendFileMessage(..., { metadata })` 단일 객체 | 객체 | 모든 파일에 동일 metadata broadcast |
| `sendFileMessage(..., { metadata })` 배열 | `Array<obj | null | undefined>` | index 별 매핑. 빈 슬롯은 metadata 미부여 |

##### 예시 — High-level (단일 파일)

```javascript
await client.sendFileMessage('room-id', file, {
    metadata: { kind: 'sticker', packId: 'daily', stickerId: 'hello' }
});
```

##### 예시 — High-level (다중 파일, index 별)

```javascript
await client.sendFileMessage('room-id', [file1, file2], {
    metadata: [
        { kind: 'sticker', stickerId: 'hello' },
        { kind: 'sticker', stickerId: 'bye' }
    ]
});
```

##### 예시 — Low-level (업로드 분리 호출)

```javascript
const meta = await client.uploadFile('room-id', file);

await client.sendMessage('room-id', {
    fileInfos: [{
        ...meta,
        metadata: { kind: 'sticker', packId: 'daily', stickerId: 'hello' }
    }]
});
```

##### 수신 — REST/WebSocket 동일

```javascript
client.on('newChatMessage', ({ message }) => {
    message.fileMetaDataList?.forEach(file => {
        if (file.metadata?.kind === 'sticker') {
            renderSticker(file.metadata.packId, file.metadata.stickerId);
        } else {
            renderFile(file);
        }
    });
});
```

##### ⚠️ 주의사항

- **JSON 직렬화 가능한 값만** 사용하세요 (string / number / boolean / null / 배열 / 중첩 객체). `Date`, `Map`, `Set`, 함수 등은 안 됩니다. SDK 의 `FileCustomMetadata` 타입이 컴파일 타임에 거부합니다.
- **key 에 `.` 포함 또는 `$` 시작 금지** (Mongo BSON field-name 제약). 중첩 객체의 키도 동일 — 위반 시 서버 `400 INVALID_INPUT_VALUE` (`validation.chat.file.metadata.key.invalid`). camelCase / snake_case 권장.
- **서버 상한: 파일 1개당 직렬화 후 4KB**. 초과 시 서버가 `400 INVALID_INPUT_VALUE` 응답 (`validation.chat.file.metadata.size`). 권장 사이즈는 1-2KB — 큰 metadata 는 MongoDB 도큐먼트와 WebSocket 페이로드를 부풀리고, 같은 채팅방의 다른 메시지 전송 지연에도 영향을 줍니다. 큰 데이터는 `metadata` 에는 ID 만 두고 별도 스토리지에서 조회하세요.
- **멱등 retry 시 첫 호출의 metadata 가 유지됩니다**. 같은 base messageId 로 재시도해도 metadata 가 갱신되지 않으니, 재시도 사이에 변하지 않는 값만 넣으세요.
- **`separateFiles: false` 로 묶이는 그룹 메시지**의 `fileMetaDataList[i].metadata` 는 i 별로 다를 수 있습니다. 같은 GALLERY 안의 파일들이 각자 자기 metadata 를 유지하므로, 화면에서 파일별 분기 렌더링이 가능합니다.

---

### 방 설정 수정 & 초대

```javascript
// 그룹 채팅방 설정 수정 (방장만, partial update — null/undefined 필드는 변경 안 함)
// roomName: max 100자
// description: max 500자
// password: PRIVATE_GROUP 만, 4~50자
// messageRetentionHours: 1~8760 (시간), null 이면 무제한
// anyoneCanInvite: 누구나 초대 가능 여부
await client.updateGroupRoom('room-id', {
    roomName: '새 이름',
    description: '새 설명',
    messageRetentionHours: 48,
    anyoneCanInvite: true      // 누구나 초대 가능으로 변경
});

// 비밀번호 변경 (PRIVATE_GROUP, 4~50자)
await client.updateGroupRoom('room-id', { password: 'newPassword' });

// 기존 그룹방에 사용자 추가 초대
// anyoneCanInvite=true 면 참가자 누구나, false 면 방장만
await client.inviteToGroupRoom('room-id', ['user-id-3', 'user-id-4']);
```

### 그룹 채팅방 추방 & 영구 차단

방장(ADMIN) 만 호출 가능. 1:1 채팅은 `leaveRoom` 으로 충분하므로 그룹 전용 기능입니다.

| 메서드 | 의미 | 재입장 |
|---|---|---|
| `kickMember(roomId, userId)` | **단순 추방** — 방에서 제거 | 가능 (초대 또는 본인 join) |
| `banMember(roomId, userId)` | **추방 + 영구 차단** — 방에서 제거 + `bannedUserIds` 등록 | 거부 (해제 전까지) |
| `unbanMember(roomId, userId)` | 영구 차단 해제 (`bannedUserIds` 에서 제거) | — |
| `getBannedMembers(roomId)` | 차단 목록 조회 (방장 UI) | — |

```javascript
// 단순 추방 — 다시 초대받으면 재입장 가능
await client.kickMember('room-id', 'user-to-kick');

// 영구 차단 — unbanMember 전까지 joinGroupRoom / inviteToGroupRoom 모두 거부됨
await client.banMember('room-id', 'user-to-ban');

// 차단 목록 (방장 관리 UI)
const banned = await client.getBannedMembers('room-id');
// [{ userId, nickname, profileUrl }, ...]

// 해제
await client.unbanMember('room-id', 'user-to-unban');
// 해제 후 실제 재입장은 별도 초대 필요 — 참가자 상태는 복원되지 않음
```

#### 에러 응답

| HTTP | code | 상황 |
|---|---|---|
| 400 | `CANNOT_KICK_SELF` | 방장이 자기 자신을 추방 시도 (나가려면 `leaveRoom` 사용) |
| 403 | `NOT_ROOM_ADMIN` | 방장 아님 |
| 403 | `USER_BANNED_FROM_ROOM` | 차단된 사용자의 `joinGroupRoom` / 차단된 사용자가 포함된 `inviteToGroupRoom` |
| 404 | `USER_NOT_IN_ROOM` | kick/ban 대상이 현재/과거 참가자가 아님 (MVP — 선제적 ban 불가) |
| 404 | `USER_NOT_BANNED` | unban 대상이 차단 목록에 없음 |

#### 추방 이벤트 수신

다른 참가자의 추방/차단을 실시간으로 받고 싶으면 리스트 구독 이벤트를 듣습니다:

```javascript
// 남은 참가자 관점 — 누군가 추방당함
client.on('roomListKicked', ({ roomId, actorId, members, activeParticipantCount }) => {
    // actorId = 추방한 방장, members[0] = 추방당한 사용자
    updateMemberList(roomId, activeParticipantCount);
});

// 본인 관점 — 내가 추방당함
client.on('roomListSelfKicked', ({ roomId, actorId }) => {
    showToast('방에서 추방되었습니다');
    removeRoomFromList(roomId);
});

// 영구 차단도 동일 패턴 (roomListBanned / roomListSelfBanned)
client.on('roomListSelfBanned', ({ roomId }) => {
    showToast('이 방에서 영구 차단되었습니다');
    removeRoomFromList(roomId);
});
```

> `roomListKicked` / `roomListBanned` 는 **추방당한 본인에게도 전달됩니다** (리스트에서 방을 제거하기 위함). 방장/다른 참가자와 본인을 구분해 처리하려면 편의 이벤트 `roomListSelfKicked` / `roomListSelfBanned` 를 사용하세요 — SDK 가 `members` 배열에 본인 userId 가 있는지 체크해 자동 분기합니다.

### 이모지 리액션

한 사용자는 메시지당 하나의 이모지만 보유. 같은 이모지 재전송 시 해제, 다른 이모지 전송 시 교체.

```javascript
// 리액션 토글
await client.toggleReaction('room-id', 'msg-id', '👍');

// 같은 이모지 재호출 → 해제
await client.toggleReaction('room-id', 'msg-id', '👍');

// 다른 이모지 호출 → 이전 리액션 교체
await client.toggleReaction('room-id', 'msg-id', '❤️');

// 수신 시 message.reactions 확인
// [{ emoji: '👍', userIds: ['user-1', 'user-2'] }, { emoji: '😂', userIds: ['user-3'] }]
```

### 메시지 고정 (Pin)

```javascript
// 메시지 고정 (방장만)
await client.pinMessage('room-id', 'msg-id');

// 고정 해제 (방장만)
await client.unpinMessage('room-id');

// 방 정보에서 고정 메시지 ID 확인: room.pinnedMessageId
```

### 메시지 삭제 & 수정

```javascript
// 모두에게 삭제 — 양쪽 "삭제된 메시지입니다" 표시
await client.deleteMessage('room-id', 'msg-id');

// 나만 삭제 — 내 화면에서만 숨김, 상대방은 원본 유지
await client.deleteMessage('room-id', 'msg-id', 'SELF');

// 메시지 수정 — 본인 메시지만 수정 가능, '수정됨' 라벨 표시
// message: 필수, max 5000자 (sendMessage 와 동일 제약)
await client.editMessage('room-id', 'msg-id', '수정된 내용입니다');
```

> **참고**: 삭제/수정은 본인 메시지만 가능합니다.
> "모두에게 삭제" 시 실시간으로 상대방 화면에도 "삭제된 메시지입니다" 가 반영됩니다.
> 수정 시 실시간으로 상대방 화면의 메시지 내용이 변경되고 '수정됨' 라벨이 표시됩니다.

### 타이핑 표시 (입력 중...)

카카오톡 스타일 "상대방이 입력 중..." 표시. 방 구독 시 자동 활성화됩니다.

```javascript
// 타이핑 시작 — input 이벤트에 연결
// 내부적으로 debounce 처리: 3초 무입력 시 자동 stopTyping
inputField.addEventListener('input', () => {
    client.startTyping('room-id');
});

// 타이핑 수동 중단 (선택 — 보통 자동 처리로 충분)
client.stopTyping('room-id');

// 메시지 전송 시 타이핑 자동 중단 (sendMessage 내부에서 호출)
await client.sendTextMessage('room-id', '안녕하세요!');
// ↑ stopTyping 자동 호출됨

// 타이핑 이벤트 수신 (본인 이벤트는 자동 필터링)
client.on('typing', ({ roomId, userId, userName, typing }) => {
    if (typing) {
        showTypingIndicator(`${userName} 님이 입력 중...`);
    } else {
        hideTypingIndicator();
    }
});
```

> **참고**: 타이핑 이벤트는 DB 에 저장되지 않는 실시간 휘발성 이벤트입니다.
> 방 구독 (`subscribeRoom`) 시 자동으로 타이핑 구독도 함께 시작됩니다.

### 메시지 조회

```javascript
// 메시지 목록 조회 (커서 기반 페이징)
const messages = await client.getMessages('room-id', {
    size: 50,
    lastId: 'last-message-id',       // 이전 페이지 마지막 ID
    lastSortValue: 1673424645123     // epoch millis
});

// 다음 페이지 로드
if (messages.data.hasNext) {
    const nextPage = await client.getMessages('room-id', {
        size: 50,
        lastId: messages.data.lastId,
        lastSortValue: messages.data.lastSortValue
    });
}
```

### 링크 미리보기 (Open Graph)

링크 미리보기는 **두 가지 경로**로 제공됩니다:

#### 1. 자동 첨부 (서버 측, 기본 동작)

메시지 본문에 `http(s)://` URL 이 포함되면 **서버가 비동기로 OG 를 파싱하여 해당 메시지에 첨부**합니다. 클라이언트는 아무 호출도 하지 않아도 되며, 메시지가 도착한 뒤 짧은 지연 후 `linkPreviewAttached` 이벤트로 카드 정보가 내려옵니다.

```javascript
client.on('linkPreviewAttached', ({ roomId, message }) => {
    // message.linkPreview = {
    //     url, title, description, imageUrl, siteName, type, previewSource
    // }
    renderLinkPreviewCard(message.messageId, message.linkPreview);
});
```

**동작 특성:**
- 메시지당 **첫 번째 URL 1개** 만 처리 (스팸 방지 + 일관된 UX)
- 파싱 실패 / 콘텐츠 없음 / 외부 사이트 차단 시 공개 DNS 로 확인되는 `http(s)` URL 만 도메인 + favicon 기반 최소 카드로 fallback (`previewSource=FAVICON_FALLBACK`)
- URL 이 유효하지 않거나 `http(s)` 가 아니거나 `localhost`/내부 IP/사설 호스트명처럼 안전하지 않은 대상이면 이벤트 발행하지 않음
- 24시간 Redis 캐시 — 같은 URL 재파싱 방지 (favicon fallback 은 캐시하지 않음)
- YouTube / 일반 OG 태그 / Twitter Card 순차 파서

#### 2. 수동 호출 (입력창 실시간 프리뷰용)

메시지 **전송 전** 입력창에서 붙여넣은 URL 의 카드를 미리 보여주고 싶을 때 사용합니다.

```javascript
const preview = await client.fetchLinkPreview('https://example.com/article');

if (preview) {
    console.log(preview.title);
    console.log(preview.description);
    console.log(preview.imageUrl);
}
```

- 미리보기를 만들 수 없으면 `null` 을 반환합니다. 단, 공개 DNS 로 확인되는 `http(s)` URL 은 OG 파싱 실패 시에도 도메인 + favicon 기반 최소 카드가 반환될 수 있습니다.
- 서명 URL, 토큰 포함 URL 같은 민감한 링크가 query string 으로 남지 않도록 body 로 전송합니다.

> 전송된 메시지의 OG 는 위 **자동 첨부** 로 처리되므로, 수동 호출은 **입력창 프리뷰 용도만** 으로 한정하는 것을 권장합니다.

### 채팅방 리스트 실시간 업데이트 (카톡 스타일)

채팅방 리스트 화면에서 **새 메시지 수신 / 방 생성 / 입장 / 퇴장** 이벤트를 실시간으로 받아 리스트 UI 를 갱신할 수 있습니다. 카카오톡, 텔레그램과 동일한 UX 를 구현할 때 사용합니다.

**특징**:
- 새 메시지가 오면 해당 방이 자동으로 **리스트 최상단** 으로 이동하고 **안 읽은 카운트** 가 증가
- 새 방이 생성되면 리스트에 즉시 추가
- **본인이 방을 나가면 리스트에서 자동으로 사라짐**
- 멀티 노드/멀티 인스턴스 환경에서 정확히 동작 (Redis Pub/Sub 기반)

#### 구독 시작

**기본: `connect()` 시 자동 구독 (권장)**

리스트 이벤트는 앱 배지, 알림, 리스트 미리보기 등 여러 화면에서 필요합니다. 카톡처럼 앱 시작 시점부터 항상 수신하도록 SDK 가 `connect()` 안에서 자동으로 구독합니다:

```javascript
const client = new TalkFlowClient({
    apiKey: 'CLIENT_KEY',
    projectId: 'your-project-id',
    jwtToken: receivedJwt            // 고객사 backend 에서 받은 JWT
    // autoSubscribeRoomList 기본값 true
});

await client.connect();
// ↑ 이 시점에 이미 /user/queue/rooms 구독 완료 → 바로 이벤트 수신 가능

// 리스트 화면 진입 전이라도 이벤트 수신됨 (배지/알림용)
client.on('roomListMessage', (event) => {
    updateAppBadge();
    // ...
});
```

**수동 제어 (opt-out)**

자동 구독이 원하지 않는 경우 `autoSubscribeRoomList: false` 로 비활성화 후 직접 호출:

```javascript
const client = new TalkFlowClient({
    apiKey: 'CLIENT_KEY',
    projectId: 'your-project-id',
    jwtToken: receivedJwt,            // 고객사 backend 에서 받은 JWT (필수)
    autoSubscribeRoomList: false      // 자동 구독 비활성화
});

await client.connect();

// 리스트 화면 진입 시 수동 구독
await client.subscribeRoomList();

// 다른 화면으로 전환 시 해제 (선택)
client.unsubscribeRoomList();

// 구독 상태 확인
client.isRoomListSubscribed();  // boolean
```

> **Tip**: 자동 구독 실패는 non-fatal 로 처리됩니다. 구독 실패가 발생해도 `connect()` 자체는 성공으로 처리되며 WARN 로그만 남습니다. 수동으로 재구독을 시도할 수 있습니다.

#### 이벤트 사용 패턴

**패턴 1: 통합 핸들러 (eventType 으로 분기)**

```javascript
import { RoomListEventType } from '@vibexnpm/talkflow';

client.on('roomListUpdate', (event) => {
    switch (event.eventType) {
        case RoomListEventType.MESSAGE_RECEIVED:
            // 해당 방을 리스트 최상단으로
            moveRoomToTop(event.roomId);
            updateLastMessage(event.roomId, event.lastMessage, event.lastMessageAt);
            // 본인이 보낸 메시지는 unread 증가 안 함
            if (event.actorId !== currentUserId) {
                incrementUnread(event.roomId, event.unreadCountDelta);
            }
            break;

        case RoomListEventType.ROOM_CREATED:
            // 새 방을 리스트에 추가 (상세 정보는 getRoomInfo 로 fetch)
            addRoomToList(event.roomId);
            break;

        case RoomListEventType.ROOM_JOINED:
            if (event.actorId === currentUserId) {
                addRoomToList(event.roomId);  // 내가 새로 입장
            } else {
                setParticipantCount(event.roomId, event.activeParticipantCount);
            }
            break;

        case RoomListEventType.ROOM_LEFT:
            if (event.actorId === currentUserId) {
                removeRoomFromList(event.roomId);  // ★ 내가 나간 방 → 제거
            } else {
                setParticipantCount(event.roomId, event.activeParticipantCount);
            }
            break;
    }
});
```

**패턴 2: 개별 이벤트 (권장, 타입별 리스너 분리)**

```javascript
// 새 메시지 수신 → 최상단 이동 + 안 읽은 카운트
client.on('roomListMessage', (event) => {
    moveRoomToTop(event.roomId);
    updateLastMessage(event.roomId, event.lastMessage, event.lastMessageAt);
    if (event.actorId !== currentUserId) {
        incrementUnread(event.roomId, event.unreadCountDelta);
    }
});

// 새 방 생성 (1:1 or 그룹)
client.on('roomListCreated', (event) => {
    addRoomToList(event.roomId);
});

// 방에 누군가 입장 (본인 포함)
client.on('roomListJoined', (event) => {
    if (event.actorId === currentUserId) {
        addRoomToList(event.roomId);
    } else {
        setParticipantCount(event.roomId, event.activeParticipantCount);
    }
});

// 방 퇴장 (다른 사람이 나감)
client.on('roomListLeft', (event) => {
    if (event.actorId !== currentUserId) {
        setParticipantCount(event.roomId, event.activeParticipantCount);
    }
});

// ★ 본인이 나간 경우 전용 편의 이벤트 - 리스트에서 제거
client.on('roomListSelfLeft', (event) => {
    removeRoomFromList(event.roomId);
});

// ★ 메시지 보관 기간 만료 - cutoffTime 이전 메시지 제거
client.on('retentionCleanup', ({ roomId, cutoffTime }) => {
    removeMessagesBefore(roomId, cutoffTime);
});
```

#### 이벤트 페이로드

모든 `roomList*` 이벤트는 동일한 구조의 페이로드를 받습니다:

```typescript
interface RoomListEvent {
    eventType: 'MESSAGE_RECEIVED' | 'ROOM_CREATED' | 'ROOM_JOINED' | 'ROOM_LEFT' | 'ROOM_UPDATED';
    roomId: string;
    actorId: string;                  // 이벤트를 일으킨 사용자 ID (발신자/입장자/퇴장자/생성자)
    members?: MemberInfo[];            // ROOM_JOINED/ROOM_LEFT 시 입장·퇴장한 사용자(들) 정보
    activeParticipantCount?: number;  // ROOM_JOINED/ROOM_LEFT 시 변경 후 정확한 참가자 수
    unreadCountDelta?: number;        // MESSAGE_RECEIVED 시 1 (본인 메시지는 무시)
    lastMessage?: string;             // MESSAGE_RECEIVED 시 메시지 내용 또는 preview
    lastMessageType?: string;         // 'TEXT' | 'IMAGE' | 'FILE' | 'VIDEO' | 'AUDIO' | 'SYSTEM'
    lastMessageAt?: string;           // ISO 8601 timestamp
    timestamp: string;                // 이벤트 생성 시각 (ISO 8601)
}

interface MemberInfo {
    userId: string;
    nickname?: string;
    profileUrl?: string;
}
```

#### 방 안 구독과 리스트 구독의 차이

| 구분 | `subscribeRoom(roomId)` | `subscribeRoomList()` |
|---|---|---|
| **대상 화면** | 채팅방 내부 (대화 화면) | 채팅방 리스트 (홈 화면) |
| **구독 경로** | `/topic/chat/{roomId}` | `/user/queue/rooms` |
| **수신 내용** | 메시지 + 읽음 + 타이핑 + 멤버 변경 | 리스트 갱신 메타데이터 |
| **자동 읽음** | `setActiveRoom(roomId)` 설정 시 해당 방만 자동 읽음 처리 | - |
| **언제 호출** | 방 들어갈 때 | 리스트 화면 진입 시 1회 |
| **이벤트** | `chatMessage`, `messageRead`, `typing`, `memberJoined`, `memberLeft` | `roomListUpdate`, `roomListMessage`, `roomListSelfLeft`, ... |

**두 구독은 독립적**이며 동시에 활성화할 수 있습니다. 일반적으로 앱 전체에서 `subscribeRoomList()` 는 1회만 호출하고, 개별 방에 들어갈 때마다 `subscribeRoom(roomId)` 를 호출합니다.

> **참고:** `memberJoined` / `memberLeft` 이벤트는 `subscribeRoomList()` 와 `subscribeRoom()` 이 모두 활성화되어 있을 때 동작합니다. SDK 가 내부적으로 roomList 이벤트를 방 수준으로 변환합니다.

#### 채팅방 내 멤버 변경 이벤트

`subscribeRoom(roomId)` 호출 시 SDK 가 자동으로 멤버 변경 이벤트를 제공합니다.
서버가 참가자 정보와 정확한 인원수를 포함하여 전달하므로, 추가 API 호출 없이 바로 UI 에 반영할 수 있습니다.

```javascript
// 멤버 입장 (단일 입장 또는 다중 초대)
client.on('memberJoined', ({ roomId, members, participantCount }) => {
    setParticipantCount(roomId, participantCount);  // "멤버 N명" 업데이트
    members.forEach(({ userId, nickname, profileUrl }) => {
        addToParticipantList({ userId, nickname, profileUrl });
    });
});

// 멤버 퇴장
client.on('memberLeft', ({ roomId, members, participantCount }) => {
    setParticipantCount(roomId, participantCount);
    members.forEach(({ userId }) => {
        removeFromParticipantList(userId);
    });
});
```

---

## 사용자 관리

> **사용자 등록/인증은 SDK 에 없습니다**. 반드시 고객사 backend 에서 Server Key 로
> `POST /api/v1/users/auth` 를 호출해서 JWT 를 발급받아야 합니다.
> 자세한 내용은 위 "프로덕션 인증 플로우" 섹션 참고.

### 고객사 backend — 사용자 인증/등록 (talkflow JWT 발급)

```javascript
// Node.js 예시 — 자사 로그인 완료 후 talkflow JWT 발급
const response = await fetch('https://chat.vibe-x.app/api/v1/users/auth', {
    method: 'POST',
    headers: {
        'X-API-KEY': process.env.TALKFLOW_SERVER_KEY,  // Server Key (환경변수)
        'X-PROJECT-ID': process.env.TALKFLOW_PROJECT_ID,
        'Content-Type': 'application/json'
    },
    body: JSON.stringify({
        userId: 'user-123',             // 고객사 회원 ID (필수, max 255자)
        nickname: '홍길동',              // 필수, max 100자
        profileImageUrl: 'https://...', // 선택, max 500자
        metadata: { department: '개발팀' } // 선택, 자유 형식 JSON object
    })
});
const { data } = await response.json();
// data.accessToken 을 브라우저 SDK 에 전달
```

### 브라우저 SDK — JWT 기반 사용자 API

#### 입력 제약사항

| API | 필드 | 제약 |
|---|---|---|
| `updateMyInfo` / `registerUser` | `nickname` | max **100자** |
| `updateMyInfo` / `registerUser` | `profileImageUrl` | max **500자** |
| `registerUser` | `userId` | max **255자** |
| `searchUsers` | `keyword` | 필수, max **50자** (서버에서 trim 처리) |
| `searchUsers` | `limit` | 1~50 (기본 20) |
| `getUsers` | `size` | 1~100 (기본 50) |

```javascript
// 내 정보 수정 (주의: metadata는 전체 교체됨)
await client.updateMyInfo({
    nickname: '새 닉네임',                  // max 100자
    profileImageUrl: 'https://...',         // max 500자
    metadata: { department: '기획팀' }      // 기존 metadata 완전히 교체
});

// 사용자 존재 여부 확인 (projectUserId = 고객사 회원 ID)
const exists = await client.checkUserExists('external-user-id');

// 사용자 목록 조회
const users = await client.getUsers({ size: 20 });

// 사용자 검색
const searchResult = await client.searchUsers({
    keyword: '홍',  // 필수, max 50자
    limit: 20       // 1-50, 기본 20
});
```

## 이벤트

---

## 입력 제약사항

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
| `sendMessage` | (반환) | `{ duplicate, messages[] }` — `messages[i].messageId` 가 서버 발급 고유 ID |
| `editMessage` | `message` | 필수, max 5000자 |
| `deleteMessage` | `deleteType` | `'ALL'` (기본) \| `'SELF'` |
| `getMessages` | `size` | 1~100, 기본 50 |

### 리액션

| API | 필드 | 제약 |
|---|---|---|
| `toggleReaction` | `emoji` | 이모지 문자 (예: `'👍'`, `'😂'`). 같은 이모지 재호출 시 해제, 다른 이모지 시 교체 |

