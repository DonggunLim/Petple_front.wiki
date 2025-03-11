## [채팅 기능]
petple에는 커뮤니티 기능과 같이 주소를 기준으로 채팅을 할수있는 기능을 제공합니다.

채팅 기능을 구현하기 위해서 socket.io를 사용하였습니다. 

socket을 이용한 실시간 통신 구현할 때 흐름 관리와 성능 최적화에 주의하며 기능을 구현해보았습니다.

## [사용자 위치 보여주기]

사용자가 채팅을 하기전, 주변 반려인들의 정보와 사용자의 현재 위치를 표시할  필요가 있었습니다. 

위치 정보 표시는 KakaoMap에서 제공해주는 마커를 이용하여 쉽게 표시 할수는 있었으나 데이터를 저장하고 가져오는 부분이 문제였습니다.

두 가지 선택사항이 있었습니다.

1. geoLocation API를 이용하여 실시간 위치 정보 이용.
2. 주소를 입력받아 주소기준으로 위치 정보 이용.

getLocation API를 이용해서 테스트를 해보니 데스크탑 환경에서는 GPS를 이용할 수 없어 정확한 위치 정보를 얻을 수 없다는 문제가 있었습니다. GPS 이용이 가능한 모바일 환경에서만 채팅 기능을 제공하는 방법도 고민해보았지만, 실시간 위치 정보는 민감한 정보가 될 수 있다고 판단하고, 사용자가 입력한 주소 정보를 기준으로 KakaoMap에 마커를 표시하는 방식으로 결정했습니다.

## [위치 정보 저장하기]
다음 으로 부딪힌 상황은 위치정보 데이터를 어떻게 가져올 것이었습니다. 위도 경도 데이터를 받아와 현재 백엔드에서 사용중인 MongoDB에 저장하는 것은 간단 하였지만, 가져오는 방식은 현재 사용자의 주소 위치 기준으로 3km 주변의 유저 정보만 가져오도록 구현하고 싶었습니다. 

해당 방법을 구현하기위해서 조사를 해보니 mongodb에서 geoJSON이라는 객체를 제공하고 있으며 함께 지리 공간 index와 쿼리를 제공하여서 이 방식을 이용하여 데이터를 조회하였습니다.

```javascript
// 위치(위도,경도)기준 주변 유저 정보 조회 API
 async findUsersByLocation(lng, lat) {
    try {
      const documents = await users
        .find(
          {
            'address.location': {
              $near: {
                $geometry: {
                  type: 'Point',
                  coordinates: [lng, lat],
                },
                $maxDistance: 3000,
              },
            },
          },
          '-userType -createdAt -updatedAt -__v',
        )
        .populate('userPet', '-_id -__v')
        .lean();
      return documents;
    } catch (error) {
      throw createError(500, '[DB에러 UserSerice.findByUsersByLocation]');
    }
  }
```

![image](https://github.com/user-attachments/assets/cfb797ec-8570-4e06-ac5d-4c485c3a5a78)

https://github.com/DonggunLim/Petple_front/blob/main/src/pages/PetFriends/index.tsx

## [socket.io 커스텀훅]
채팅 기능에서 사용되는 소켓은 커스텀 훅으로 만들어 재사용성을 높이고 로직을 분리했습니다. 이를 위해 socket.io가 제공하는 Namespace와 Room 개념을 활용했습니다.
Namespace는 채팅용 소켓 연결을 다른 기능의 소켓 연결과 분리하여, 채팅만을 위한 연결 관리를 더욱 간편하게 하기 위해 사용했습니다. 

프론트엔드는 참여하는 사용자의 아이디를 기준으로 고유한 roomId를 생성하고, 이 roomId를 이용하여 각 사용자가 특정 Room에 입장하도록 했습니다. 백엔드에서는 해당 roomId에 속한 유저들에게 emit,on 이벤트로 메시지를 전달하고 있습니다.


```javascript
const useChatSocket = ({
  signinedUser,
  preMessages,
  targetUser,
}: UseChatSocketProps) => {
  const [isConnected, setIsConnected] = useState(false);
  const [roomId, setRoomId] = useState("");
  const [messages, setMessages] = useState<ChatMessageType[]>(
    preMessages ?? []
  );
  const socketRef = useRef<Socket>(null);

  const sendMessage = (text: string) => {
    if (!text || !roomId || !socketRef.current) return;
    socketRef.current.emit("send_message", {
      roomId,
      text,
      from: {
        id: signinedUser.userId,
        nickName: signinedUser.userNickName,
        userPet: signinedUser.userPet,
        profileImage: signinedUser.userImage,
      },
      to: {
        id: targetUser._id,
        nickName: targetUser.nickName,
        userPet: targetUser.userPet,
        profileImage: targetUser.profileImage,
      },
    });
  };

  const scrollToBottom = () => {
    window.scrollTo({
      top: document.documentElement.scrollHeight,
      behavior: "smooth",
    });
  };

  useEffect(() => scrollToBottom(), [messages]);
  useEffect(() => {
    const socket = io(`${config.app.backendUrl}`, {
      transports: ["websocket"],
      reconnectionDelayMax: 10000,
    });
    socketRef.current = socket;

    socket.on("connect", () => {
      setIsConnected(true);
    });

    socket.on("receive_message", (message) => {
      setMessages((prev) => [...prev, message]);
    });

    socket.on("disconnect", () => setIsConnected(false));
    return () => {
      socket.disconnect();
    };
  }, []);

  useEffect(() => {
    if (socketRef.current && signinedUser && signinedUser.userId) {
      const roomId = [signinedUser.userId, targetUser._id].sort().join("-");
      setRoomId(roomId);
      socketRef.current.emit("join_room", roomId);
    }
  }, [signinedUser, socketRef]);

  return { messages, isConnected, sendMessage };
};

export default useChatSocket;
```

## [이전 메시지 데이터]
초기 이전 메시지 데이터는 소켓연결을 이용해서 데이터를 받게 진행을 하였습니다. 그런데 소켓통신을 통해 데이터를 받는 부분에서 소켓자원의 낭비가 걱정이 되어서 일반 REST API 요청을 통해 데이터를 가져오는 방식으로 변경하였습니다. 결과적으로 최초 데이터는 API 호출 한번으로 불러오고, 이후의 데이터는 소켓 연결을 통해 주고받게 만들었습니다. 

```tsx
const ChatPage = () => {
  const { nickname: targetUserNickname } = useParams();
  const navigate = useNavigate();
  const signinedUser = userAuthStore();
  const {
    data: { targetUser, chat },
  } = useSuspenseQuery({
    queryKey: ["prevMessage", targetUserNickname],
    queryFn: () => targetUserNickname && getPrevMessages(targetUserNickname),
    gcTime: 0,
  });
  const { messages, isConnected, sendMessage } = useChatSocket({
    signinedUser,
    preMessages: chat?.messages,
    targetUser,
  });
  return (
    isConnected && (
      <div className={styles.wrapper}>
        <Helmet>
          <title>{`${targetUser?.nickName}님과의 채팅 | PetPle`}</title>
          <meta
            name="description"
            content={`${targetUser?.nickname}님과 실시간 채팅을 즐겨보세요.!`}
          />
        </Helmet>
        <Header />
        <div className={styles.chat_header}>
          <div
            className={styles.back_button}
            onClick={() => navigate("/petfriends")}
          >
            <img src="/images/prev.png" alt="뒤로가기 버튼 아이콘" />
          </div>
          <h1>
            {targetUser.userPet[0]?.name ?? targetUser.nickName}님 과의 대화방
          </h1>
        </div>
        <ChatList messages={messages} signinedUser={signinedUser} />
        <ChatInput sendMessage={sendMessage} />
      </div>
    )
  );
};

export default ChatPage;

```

## [마주쳤던 이슈들]

### 대화 참여시 이전 최시 데이터를 가져오지 못하는 현상
useSuspenseQuery를 이용하여 데이터를 가져오는데 데이터를 캐싱해서 나오던 문제상황이었습니다. gcTime을 0으로 맞추어 캐싱이 되지않고 최신데이터를 가져오도록 수정하였습니다.

### 소켓연결이 두번 일어나는 상황
소켓연결과 해제를 주의하면서 작업을 하였습니다만, 개발자 도구로 확인을 해보니 채팅 소켓 연결을 하지않았는데도 소켓연결이 되어있었습니다. 
찾아보니 vite 개발환경에서 HMR기능을 위해서 웹소캣 연결을 하고 있었습니다.

### 배포환경에서 socket연결 실패 상황
현재 배포환경에서는 Nginx를 proxy server로 이용해서 백엔드(3001)와 프론트엔드(3000)를 연결해주고 있습니다. 각 엔드 포인트는 도커로 컨테이너를 만들어서 실행되고 있습니다. RESTAPI환경 연결은 성공하였지만, socket연결이 되지 않아 확인해보니, 소켓 연결을 위한 proxt설정이 되어 있지않았습니다. 

nginx default.conf파일에 /socket-io/ 경로로 프록시 설정을 추가 해주었습니다. 
```
location /socket.io/ {
    proxy_pass http://socket-server;
    proxy_redirect off;

    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}

```
proxy_http_version 1.1; WebSocket 통신 프로토콜 전환을 위해 1.1로 설정.

proxy_set_header Upgrade $http_upgrade; 클라이언트의 WebSocket 업그레이드 요청을 서버에 전달.

proxy_set_header Connection "upgrade"; 연결을 WebSocket으로 전환 요청.

![image](https://github.com/user-attachments/assets/06fe50ab-bfca-40dc-9e7d-bdd9ea7a922b)



[frontEnd]

https://github.com/DonggunLim/Petple_front/blob/main/src/pages/PetFriends/index.tsx

https://github.com/DonggunLim/Petple_front/tree/main/src/pages/Chat

[backEnd]

https://github.com/DonggunLim/Petple_back/tree/main/src/socket

https://github.com/DonggunLim/Petple_back/tree/main/src/controllers/chat

