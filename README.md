# 우리끼리 (WooriKkiri)
> 모임 일정 조율부터 투표, 공지까지 한 앱 안에서 끝내는 모임 관리 앱

<img width="1600" height="1000" alt="00_main" src="https://github.com/user-attachments/assets/44203e72-3009-4654-8abf-93fa33ab06ed" />


<p align="center">
  <img src="https://img.shields.io/badge/%EA%B8%B0%EA%B0%84-2026.03%20~%202026.07-F3ECE3?style=flat-square&labelColor=3B342E" height="26" alt="기간 2026.03 ~ 2026.07"/>
  <img src="https://img.shields.io/badge/%ED%8C%80-2%EC%9D%B8%20%28FE%201%20%C2%B7%20BE%201%29-F3ECE3?style=flat-square&labelColor=3B342E" height="26" alt="팀 2인 (FE 1 · BE 1)"/>
  <img src="https://img.shields.io/badge/%ED%94%8C%EB%9E%AB%ED%8F%BC-Android%20%C2%B7%20React%20Native-F3ECE3?style=flat-square&labelColor=3B342E" height="26" alt="플랫폼 Android · React Native"/>
  <img src="https://img.shields.io/badge/%EC%97%AD%ED%95%A0-Frontend%20100%25-F3ECE3?style=flat-square&labelColor=3B342E" height="26" alt="역할 Frontend 100%"/>
</p>

<p align="center">
  🔗 <a href="https://holly-sandwich-131.notion.site/40e2f960581c81819442c988e8146822">노션 상세 페이지</a> · <a href="https://github.com/woorikkiri/back-end">백엔드 레포</a> · <a href="https://stingy-girdle-af8.notion.site/39c258a222c480fcb79fc5ff6fe420ed?v=362258a222c48264bd48883c791b311b&source=copy_link">API 명세서</a>
</p>

<br/>

## 📌 프로젝트 소개
단톡방에서 모임 날짜를 정하다 보면 이야기가 금방 다른 대화에 묻히고, 누가 언제 되는지 아무도 정리하지 않게 됩니다.
**우리끼리**는 모임원이 각자 가능한 날짜를 고르면, 겹치는 날을 한눈에 보여주는 모임 관리 앱입니다. 정해진 날짜는 일정으로 확정하고, 투표와 공지, 알림까지 앱 안에서 이어집니다.

<br/>

## ✨ 주요 기능

### 📅 일정 조율

<img width="1600" height="1000" alt="01_schedule_poll" src="https://github.com/user-attachments/assets/ddd4cc63-fa15-4e51-89db-f5b76d0c1016" />

- 가능 인원수에 따라 날짜 색을 4단계로 표시 (`react-native-calendars`의 `markedDates` 활용)
- 내가 고른 날짜는 초록 점으로 구분, 필수 참여자를 고르면 그 사람의 가능일을 칩으로 표시

<br/>

### 🗳 투표

<img width="1600" height="1000" alt="02_vote" src="https://github.com/user-attachments/assets/a4faecbc-67c5-4571-a74a-1163b8bc6443" />

- 복수 선택·익명 투표를 바텀시트에서 진행 (`@gorhom/bottom-sheet`)
- 참여자 화면의 득표율 도넛 차트를 `react-native-svg`로 직접 구현

<br/>

### 📆 확정 일정

<img width="1600" height="820" alt="03_schedule" src="https://github.com/user-attachments/assets/535f9a2e-6e49-41f0-9129-90463b8aa07d" />

- 오늘 기준으로 다가오는 일정(가까운 순)과 지난 일정(최근 순, 3개 이후 더보기)을 나눠 표시
- 캘린더에서 일정이 있는 날에 점 표시

<br/>

### 🔔 알림

<img width="1600" height="820" alt="04_notification" src="https://github.com/user-attachments/assets/0724d061-de2c-4579-9af3-d79618700193" />

- `expo-notifications`로 FCM 기기 토큰을 발급해 서버에 등록
- 알림을 누르면 해당 모임 화면으로 이동, 알림 종류별로 켜고 끄기 가능

<br/>

### 그 외 기능

- 회원가입 / 로그인 / JWT 인증
- 이메일 인증 기반 비밀번호 재설정 / 로그인 후 비밀번호 변경
- 프로필 조회·수정 (닉네임, 프로필 이미지 변경·삭제)
- 모임 생성 / 초대코드로 멤버 초대 및 모임 참여
- 모임 권한 관리 (방장 위임, 멤버 강퇴, 모임 나가기, 모임 수정·삭제)
- 게시글 작성·수정·삭제 / 공지 등록 / 댓글 / 게시글 이미지 첨부
- 캘린더 월별·일별 일정 조회
- 일정 조율 상태 배지 (조율중 · 마감 임박 · 마감)

<br/>

## 🛠 기술 스택
| 분야 | 기술 |
|---|---|
| Framework | React Native, Expo, Expo Router |
| Language | TypeScript |
| State | Zustand |
| Storage | AsyncStorage |
| UI | react-native-calendars, @gorhom/bottom-sheet, react-native-svg, react-native-popover-view, lucide-react-native |
| Notification | Firebase Cloud Messaging (expo-notifications) |
| Backend | Spring Boot, MySQL, AWS (백엔드 담당: 예은, [백엔드 레포](https://github.com/woorikkiri/back-end)) |

<br/>

## 👥 팀원 및 역할
| 이름 | 역할 | 담당 |
|---|---|---|
| 안소연 ([@thdus02](https://github.com/thdus02)) | Frontend | UI/UX 설계, 전체 화면 구현, 상태 관리, FCM 클라이언트 처리, 로고 제작 |
| 예은 | Backend / Infra | API 서버, DB 설계, AWS 배포, FCM 발송 |

<br/>

## 🏗 구조

### 시스템 구성
```
    React Native 
        │ 
    REST API (HTTP) 
        │
    Spring Boot 
            ├── Spring Security 
            ├── JWT 
            ├── JPA 
            └── FCM 
        │ 
    MySQL (AWS RDS) 
        │ 
    AWS EC2 
        │ 
    AWS S3
```

### 폴더 구조
```
woorikkiri/
├── app/                      # Expo Router 화면
│   ├── (tabs)/               # 홈 · 캘린더 · 설정 탭
│   ├── group/[meetingId]/    # 모임 상세 (게시판 · 일정조율 · 투표 · 멤버)
│   └── mypage/
├── components/
│   ├── group/                # 도메인별 컴포넌트 (board · member · schedule · vote)
│   └── ui/                   # 공통 컴포넌트 (Button, Header, Modal 등)
├── constants/                # theme.ts, api.ts
├── hooks/                    # 커스텀 훅 (useAuth, useVote, usePushToken 등)
├── store/                    # Zustand (useAuthStore, useMeetingStore)
└── utils/                    # date.ts
```

### 상태 관리
- 인증 상태(토큰, 유저 ID)는 Zustand `useAuthStore`로 전역 관리하고 AsyncStorage에 저장
- 화면별 데이터(투표, 일정 조율, 알림)는 커스텀 훅으로 조회하고, `useFocusEffect`로 화면에 돌아올 때마다 다시 조회

<img width="600" alt="state_management_flow" src="https://github.com/user-attachments/assets/547bc560-4d4e-47f7-ada1-5efd1c7505d5" />

<br/>

## 🔨 트러블슈팅
<details>
<summary><b>투표 기능 prop drilling</b> → 중간 컴포넌트를 없애고 <code>useVote</code> 훅으로 분리</summary>

<br/>

**문제**: 투표 기능을 `VoteTab → VoteList → VoteCard` 3단계 컴포넌트로 나눴습니다. 처음에는 삭제 기능 하나만 있어서 `onDelete` prop 하나만 넘기면 됐지만, 종료·수정 기능이 추가되면서 prop을 하나 바꾸거나 추가할 때마다 세 파일을 모두 고쳐야 했습니다. 예를 들어 `onDelete`를 `onSuccess`로 이름만 바꾸는 작업도 세 파일에 전부 반영해야 했습니다.

**원인**: `VoteList`가 prop을 직접 쓰지 않고 `VoteCard`로 그대로 전달만 하고 있었습니다. 전형적인 prop drilling 구조였습니다.

**해결**: API 호출과 상태 관리를 `useVote` 커스텀 훅으로 분리하고, 전달만 하던 `VoteList`를 없애 `VoteTab`이 레이아웃을 직접 담당하도록 바꿨습니다.

```
변경 전: VoteTab → VoteList → VoteCard   (prop drilling)
변경 후: useVote(API·상태) + VoteTab(레이아웃) → VoteCard(UI만)
```

```tsx
// useVote.ts
export default function useVote(meetingId: number) {
  const [votes, setVotes] = useState<VoteItem[]>([]);

  const handleDelete = async (voteId: number) => {
    const res = await fetch(API.deleteVote(voteId), { method: 'DELETE', ... });
    if (!res.ok) return false;
    await fetchVotes();
    return true;
  };

  return { votes, loading, fetchVotes, handleDelete, handleClose, ... };
}

// VoteTab.tsx — VoteCard에 바로 전달
<VoteCard
  onDelete={() => handleDelete(item.voteId)}
  onClose={() => handleClose(item.voteId)}
/>
```

**배운 점**: 컴포넌트를 나누는 것 자체가 목적이 되면 안 된다는 걸 알게 됐습니다. 중간에 prop만 전달하는 컴포넌트가 생기면 오히려 유지보수가 어려워집니다. 여러 컴포넌트가 같은 데이터를 다룰 때는 훅으로 로직을 분리하는 것이 낫다는 기준이 생겼습니다.

</details>

<details>
<summary><b>알림 읽음 처리 클로저 문제</b> → 알림함에 들어올 때 바로 읽음 처리하도록 변경</summary>

<br/>

**문제**: 알림함에 머무는 동안은 안 읽음 상태를 유지하다가, 화면을 나갈 때 한꺼번에 읽음 처리하려고 했습니다.

```tsx
useFocusEffect(
  useCallback(() => {
    fetchNotifications();
    return () => {
      markAllAsRead(); // notifications가 항상 빈 배열로 캡처됨
    };
  }, [])
);
```

**원인**: `useCallback`의 의존성 배열이 `[]`라서, `markAllAsRead`가 처음 화면이 그려질 때의 `notifications`(빈 배열)를 클로저로 붙잡은 채 고정되어 있었습니다. 이후 `setNotifications`로 값이 바뀌어도 cleanup 함수는 처음 값을 계속 참조했습니다.

**1차 해결과 새 문제**: `useRef`로 최신 값을 따로 저장하고 cleanup에서 ref를 참조하게 바꾸자 읽음 처리는 정상적으로 됐습니다. 그런데 cleanup에서는 요청을 보내기만 하고 끝날 때까지 기다릴 수 없어서, 홈 화면으로 돌아왔을 때 읽음 처리가 끝나기 전에 배지 확인이 먼저 실행되어 배지가 바로 사라지지 않았습니다.

```tsx
const notificationsRef = useRef<NotificationItem[]>([]);
// fetchNotifications 안에서
notificationsRef.current = data;

const markAllAsRead = () => {
  const unreadIds = notificationsRef.current.filter(n => !n.read).map(n => n.id);
  unreadIds.forEach(id => fetch(API.readNotification(id), { method: 'PATCH', ... }));
  // 요청을 보내기만 하고 기다리지 않아서, 홈 화면이 먼저 배지를 확인함
};
```

**최종 해결**: 뒤로가기 버튼을 바꿔 요청이 끝날 때까지 기다리게 하는 방법도 있었지만, 계속 덧대기보다 처음부터 다시 생각해 보니 꼭 "나갈 때" 처리할 필요가 없었습니다. 알림함에 들어오자마자 서버에는 읽음 처리 요청을 보내고, 화면에서는 원래 강조 상태를 그대로 보여 주는 방식으로 바꿨습니다. 클로저 문제와 타이밍 문제가 함께 사라졌고, cleanup과 useRef 코드도 필요 없어졌습니다.

```tsx
const fetchNotifications = async () => {
  const data: NotificationItem[] = await response.json();
  setNotifications(data); // 화면엔 원래 read 상태 그대로 보여줌 (강조 유지)

  // 서버엔 바로 읽음 처리
  const unreadIds = data.filter(n => !n.read).map(n => n.id);
  unreadIds.forEach(id => {
    fetch(API.readNotification(id), {
      method: 'PATCH',
      headers: { 'Authorization': `Bearer ${userToken}` },
    }).catch((e) => console.error('읽음 처리 실패', id, e));
  });
};
```

**배운 점**: `useCallback`과 `useEffect`의 클로저가 의존성 배열 시점의 값을 고정한다는 걸 직접 겪으며 이해했습니다. 그리고 문제를 하나씩 덧대어 막다 보면 코드가 점점 복잡해지는데, 한 발 물러나 요구사항을 다시 정의하는 편이 더 단순한 답일 때가 있다는 걸 배웠습니다.

</details>

<br/>

## 🔧 아쉬운 점
- 로그인 토큰을 암호화되지 않는 AsyncStorage에 저장했습니다. 개발 중 사용한 Expo Go에서 expo-secure-store가 동작하지 않아 보류했으며, 실제 배포라면 expo-secure-store로 교체해야 합니다.
- 서버와 HTTP로 통신해 토큰이 암호화되지 않은 채 오갑니다. 실제 서비스라면 도메인과 SSL 인증서를 적용해 HTTPS로 바꿔야 합니다.

<br/>

## 🚀 실행 방법
```bash
# 필요 환경: Node.js 20.19.4 이상, Android Studio (Android SDK, JDK 17)
npm install

# 1. Firebase 콘솔에서 받은 google-services.json을 프로젝트 루트에 추가 (보안상 레포에서 제외)
# 2. 서버 주소는 constants/api.ts의 BASE_URL에서 변경

npx expo run:android
```
> FCM과 expo-dev-client를 사용하므로 Expo Go가 아닌 개발 빌드로 실행해야 합니다. 처음 실행하면 `android` 폴더가 자동으로 만들어집니다.

> 현재 백엔드 서버 운영이 종료되어, 앱을 실행해도 로그인 등 실제 데이터 연동은 동작하지 않습니다.
