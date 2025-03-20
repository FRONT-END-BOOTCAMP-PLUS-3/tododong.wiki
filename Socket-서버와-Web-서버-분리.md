## 문제

서버 자원 부족 및 성능 저하
    
→ 호스팅 중인 서버의 메모리 사용량이 900 ~ 1000mb를 차지하고, cpu 사용량 80%이상 유지됨
    
<br />

## 원인

- `server.js`와 Next.js의 충돌
    
    `server.js`에서 `WebSocket 서버`를 관리하면, 지속적인 연결과 리소스 경쟁으로 인해 Next.js 최적화 기능이 제대로 동작하지 않을 수 있음
    
    - Next.js의 자동 최적화(코드 스플리팅, 이미지 최적화 등)
    - SSR(서버 사이드 렌더링) 처리

- 서버의 역할 차이
    - `Web 서버`(**Next.js**)는 HTTP 기반의 짧은 요청-응답 구조에 맞춰져, **웹 페이지와 API 요청에 대한 응답**을 제공하는 역할
    - `WebSocket 서버`(**Socket.io**)는 상태 유지형(stateful) 연결로 **지속적인 연결 관리 및 실시간 데이터 전송**에 적합

<br />

## 개선

`WebSocket 서버`와 `Web 서버` 분리

→ 별도의 `WebSocket` 프로젝트를 생성하고 `Web 서버`와 분리하여 호스팅

`tododong-background/server.js`

```jsx
import { createServer } from 'http';
import { Server } from 'socket.io';

const port = process.env.PORT || 3021;
const httpServer = createServer();

const io = new Server(httpServer, {
  cors: {
    // origin: '*',
    origin: 'https://tododong.com',
    methods: ['GET', 'POST'],
  },
});

io.on('connection', (socket) => {
  console.log('✅ 클라이언트 연결됨:', socket.id);

  socket.on('joinRoom', ({ gameId }) => {
    console.log(`User joined room: ${gameId}`);
    socket.join(gameId);
  });

  socket.on('newMessage', (data) => {
    io.to(data.gameId).emit('newMessage', data);
  });

  socket.on('disconnect', () => {
    console.log('❌ 클라이언트 연결 종료:', socket.id);
  });
});

httpServer.listen(port, '0.0.0.0', () => {
  console.log(`🚀 Socket.IO 서버 실행 중: http://0.0.0.0:${port}`);
});
```

`PM2`

![11](https://github.com/user-attachments/assets/1130eada-1c7c-4936-b9ea-64ded694b21a)

<br />

## 결론

1. 각 서버의 역할 이해와 자원 관리 최적화
    - `WebSocket 서버`는 클라이언트와의 **지속적인 연결을 관리**와 **실시간 데이터 전송**에 최적화된 서버
    - `Web 서버`는 **웹 페이지 렌더링** 및 **API 요청**에 응답
    - 각 서버의 역할을 분리하면 부하를 효과적으로 분산시킬 수 있음

2. 안정성 향상
    - 서버가 분리되면 한쪽이 다운 되더라도 다른 서버는 계속 작동할 수 있어 **서비스 안정성**이 향상

3. 확장성과 유지보수성
    - `WebSocket 서버`는 클라이언트 연결 수가 많아지면 **수평 확장**(Scale-out)하여 처리할 수 있고, `Web 서버`는 트래픽이 많을 경우 별도로 확장할 수 있음.
    - 각 서버의 역할이 명확하여 코드 관리가 더 용이해지고, 각 서버의 유지보수도 향상