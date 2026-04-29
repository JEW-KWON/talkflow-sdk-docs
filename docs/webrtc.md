# WebRTC (음성 / 영상 통화)

> 1:1 통화, 그룹 통화, 미디어 제어, 디바이스 관리, TURN 서버 설정.

---

## 그룹 통화

```javascript
// 통화 시작
await client.startCall({
    roomId: 'call-room-id',
    isGroup: true,
    mediaConstraints: { video: true, audio: true }
});

// 원격 트랙 수신 이벤트
client.on('remoteTrack', ({ peerId, track, streams }) => {
    const videoElement = document.getElementById(`video-${peerId}`);
    videoElement.srcObject = streams[0];
});

// 통화 종료
client.endCall();

// 현재 통화 중인지 확인
const inCall = client.isInCall();

// 현재 통화방 ID
const currentRoomId = client.getCurrentRoom();

// 참여자 목록
const participants = client.getParticipants();
```

### 통화방 관리 (REST API)

```javascript
// 통화방 생성
const callRoom = await client.createCallRoom({
    roomName: '통화방 이름',
    isGroup: true,
    chatRoomId: 'linked-chat-room-id'  // 선택
});

// 통화방 정보 조회
const roomInfo = await client.getCallRoom('call-room-id');

// 통화방 참여 (API)
await client.joinCallRoomApi('call-room-id');

// 통화방 나가기 (API)
await client.leaveCallRoomApi('call-room-id');
```

### 통화 초대 수신

`connect()` 시 자동으로 개인 WebRTC 채널이 구독되어 통화 초대를 받을 수 있습니다.

```javascript
// 그룹 통화 초대 수신 (createCallRoom으로 초대받은 경우)
client.on('callInvitation', async ({ callRoomId, title, hostUserId, maxParticipants }) => {
    if (confirm(`${hostUserId}님이 "${title}" 통화에 초대했습니다. 참여하시겠습니까?`)) {
        // 통화방 참여
        await client.joinCallRoomApi(callRoomId);
        await client.startCall({
            roomId: callRoomId,
            isGroup: true,
            mediaConstraints: { video: true, audio: true }
        });
    }
});

// 통화 수신 대기 상태 확인
client.isIncomingCallsEnabled();  // true (connect 후)

// 수동으로 통화 수신 비활성화/활성화
client.disableIncomingCalls();
await client.enableIncomingCalls();
```

### 1:1 통화

```javascript
// 통화 요청 (targetUserId = 상대방의 내부 userId)
await client.callUser('target-user-id');

// 1:1 수신 통화 처리
client.on('incomingCall', async ({ callerId }) => {
    if (confirm('통화를 수락하시겠습니까?')) {
        await client.acceptCall(callerId);
    } else {
        client.rejectCall(callerId);
    }
});

// 상대방이 통화 중일 때
client.on('callBusy', ({ userId }) => {
    alert('상대방이 통화 중입니다.');
});
```

### 미디어 제어

```javascript
// 비디오 토글
const videoEnabled = client.toggleVideo();

// 오디오 토글
const audioEnabled = client.toggleAudio();

// 비디오/오디오 직접 설정
client.setVideoEnabled(false);  // 비디오 끄기
client.setAudioEnabled(true);   // 오디오 켜기

// 화면 공유
await client.startScreenShare();
client.stopScreenShare();

// 디바이스 전환
const devices = await client.getDevices();
await client.switchDevice(devices.videoInputs[1].deviceId, 'video');

// 로컬 스트림 가져오기
const localStream = client.getLocalStream();
```

### 비디오 설정

```javascript
// 비디오 해상도/프레임레이트 변경
await client.applyVideoConstraints({
    width: 1280,
    height: 720,
    frameRate: 30
});

// 현재 비디오 설정 조회
const videoSettings = client.getVideoSettings();
// { width: 1280, height: 720, frameRate: 30, deviceId: '...', ... }

// 현재 오디오 설정 조회
const audioSettings = client.getAudioSettings();
```

### 디바이스 변경 감지

```javascript
// 디바이스 변경 감지 시작
client.startDeviceChangeDetection();

// 디바이스 변경 이벤트 수신
client.on('deviceChange', (devices) => {
    console.log('사용 가능한 디바이스:', devices);
    // { videoInputs: [...], audioInputs: [...], audioOutputs: [...] }
});

// 디바이스 변경 감지 중지
client.stopDeviceChangeDetection();
```

### 연결 통계 (디버깅용)

```javascript
// 특정 피어의 연결 통계
const stats = await client.getStats('peer-user-id');
// RTCStatsReport 객체 반환

// 모든 피어 연결 상태 요약
const summary = client.getConnectionSummary();
// {
//   'peer-1': { connectionState: 'connected', iceConnectionState: 'connected', ... },
//   'peer-2': { connectionState: 'connecting', ... }
// }

// 현재 미디어 상태
const mediaState = client.getMediaState();
// { videoEnabled: true, audioEnabled: true, streamInfo: { ... } }
```

## 사용자 관리

---

## TURN 서버 설정

WebRTC 통화 시 TURN 서버가 필요합니다. SDK는 통화 시작 시 자동으로 TURN credentials를 발급받습니다.

```javascript
// 방법 1: 자동 설정 (권장)
// 통화 시작 시 서버에서 TURN credentials 자동 발급
await client.startCall({ roomId: 'room-id' });

// 방법 2: 미리 ICE 서버 초기화
// 통화 시작 전에 미리 TURN credentials 발급 (더 빠른 연결)
await client.initializeIceServers();
await client.startCall({ roomId: 'room-id' });

// 방법 3: 수동 설정
// 클라이언트 초기화 시 직접 ICE 서버 지정
const client = new TalkFlowClient({
    apiKey: 'your-api-key',
    projectId: 'your-project-id',
    iceServers: [
        { urls: 'stun:stun.l.google.com:19302' },
        { urls: 'turn:your-turn.com:3478', username: 'user', credential: 'pass' }
    ]
});
```

**TURN credentials API 직접 호출:**

```javascript
// TURN 서버 인증 정보 직접 가져오기
const turnData = await client.getTurnCredentials();
// { iceServers: [{ urls: 'turn:...', username: '...', credential: '...' }] }
```

---

### WebRTC 이벤트

| 이벤트 | 설명 |
|--------|------|
| `localStreamStarted` | 로컬 스트림 시작 |
| `localStreamStopped` | 로컬 스트림 중지 |
| `remoteTrack` | 원격 트랙 수신 |
| `callStarted` | 통화 시작 |
| `callEnded` | 통화 종료 |
| `callRequested` | 통화 요청 완료 |
| `callAccepted` | 통화 수락됨 |
| `callRejected` | 통화 거절됨 |
| `callBusy` | 상대방이 통화 중 |
| `incomingCall` | 1:1 수신 통화 (callUser) |
| `incomingCallWhileBusy` | 통화 중 수신 요청 (자동 거절됨) |
| `callInvitation` | 그룹 통화 초대 (createCallRoom) |
| `userJoined` | 사용자 입장 |
| `userLeft` | 사용자 퇴장 |
| `participantLeft` | 참여자 퇴장 |
| `participantMediaState` | 참여자 미디어 상태 변경 |
| `peerConnected` | 피어 연결 완료 |
| `peerDisconnected` | 피어 연결 해제 |
| `peerClosed` | 피어 연결 종료 |
| `screenShareStarted` | 화면 공유 시작 |
| `screenShareEnded` | 화면 공유 종료 |
| `mediaStateChanged` | 미디어 상태 변경 |
| `deviceChange` | 디바이스 변경 감지 |
| `error` | WebRTC 에러 |


---

## 입력 제약사항

### WebRTC

| API | 필드 | 제약 |
|---|---|---|
| `startCall` | `roomId` | 필수 |
| `startCall` | `isGroup` | 기본 `false` |
| `startCall` | `mediaConstraints` | 기본 `{ video: true, audio: true }` |
| `callUser` / `acceptCall` | `mediaConstraints` | 기본 `{ video: true, audio: true }` |
| `applyVideoConstraints` | `constraints` | `{ width, height, frameRate }` |
| `switchDevice` | `kind` | `'video'` \| `'audio'` |

