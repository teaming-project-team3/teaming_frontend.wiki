# webRTC환경에서 socket.io로 유저 포트폴리오 정보를 추가적으로 받아보자!

<h3><b>🎫 문제 상황 🎫</b></h3>

> 유저의 레이더차트와 포트폴리오를 띄워야 하는데... 데이터를 어떻게 보낼 수 있을까?

![portfolio](https://user-images.githubusercontent.com/55970155/163025643-a929e6d6-1a33-4f1d-bf55-3103df9f7e6b.PNG)

---

<h3><b>🔎 문제 접근 🔎</b></h3>

📃 방법 1 📃
<details>
    <summary>
        <b>socket ID와 유저명, 방이름을 전송할 수 있던데, 같은 방법으론 안될까?</b>
    </summary>
    <br>접근방법 : 매개변수에 추가로 유저의 정보를 넣어 보내보자!
    <br>프론트에선 받을 수 있긴한데... 별도의 state로 관리하자니 뷰를 업데이트 하는 과정속에서 
    <br>유저데이터 or 포트폴리오데이터가 먼저 update되면서 <b>데이터가 먼저 업데이트 되기 전에 null 접근</b>을 해버리네..
    <br>받아온 데이터를 가공하면 되긴하지만.. 백엔드에서 데이터를 가공해서 보내준다면 어떨까?
    <br><b>결론</b> : No ❌, 백엔드에서 데이터를 가공해서 하나의 매개변수로 보내주면 편할 것 같아!
</details>

📃 방법 2 📃
<details>
    <summary>
        <b>그럼 데이터를 가공해서 객체 속에 추가로 포트폴리오 데이터까지 받아보자!</b>
    </summary>
    <br>접근방법 : 백엔드에서 accept_join, offer시 포트폴리오데이터까지 가공된 유저데이터를 보내줘 보자!
    <br><b>결론</b> : Yes 👌, 해결방법을 보자!
</details>

---

<h3><b>👍 해결 방법 👍</b></h3>

추가적으로 가공된 데이터를 받아와 비디오, 차트, 포트폴리오 모달에 연동해보자!

1️⃣ 백엔드와 가공된 데이터구조를 맞춰본다.

> userObjArr.json
```
[
  {
    targetRoomObjUsers: {
      socketId: 'RrCKrfpXsnY6TKz8AAAH',
      nickName: '이원진&2154631251',
      video: true,
      audio: false
    },
    usersStackObj: {
      userId: new ObjectId("624741a2a105655883dfe5e6"),
      nickname: '이원진&2154631251',
      profileUrl: 'http://k.kakaocdn.net/dn/bpHX59/btrngPXeYkx/sm1KscMFVwjJEgUGqARknk/img_640x640.jpg',
      position: '',
      stack: [Object],
      socketId: 'RrCKrfpXsnY6TKz8AAAH'
    }
  }
]
```

2️⃣ 받아온 데이터를 state와 연동하고, 각 컴포넌트에 넘겨준다.

> UserSlider.js
```

    socket.on("accept_join", async (userObjArr) => {

      setUserList(userObjArr);
      // eslint-disable-next-line react-hooks/exhaustive-deps
      userInfo=[...userInfo, ...userObjArr];

      // eslint-disable-next-line react-hooks/exhaustive-deps
      userStats = userObjArr.map((res)=>{
        return res.usersStackObj;
      })
      props.statusCallBack(userStats);
      
      // eslint-disable-next-line react-hooks/exhaustive-deps
      myStat = userStats.filter((res)=>{
        return res.socketId===socket.id
      })
      props.myStatusCallBack(myStat);

   ...

   socket.on("offer", async (offer, remoteSocketId, remoteNickname, userStat) => {
      const data = {targetRoomObjUsers:{socketId: remoteSocketId, nickName: remoteNickname, video: false, audio: false},
                    usersStackObj: userStat};
      setUserList((prev)=>[...prev, data]);
      userInfo=[...userInfo, data];
      props.statusCallBack(userInfo.map((res)=>res.usersStackObj));

```

<a href="https://github.com/teaming-project-team3/teaming_frontend/blob/master/src/Components/Organisms/projectRoom/UserSlider.js">상세코드 바로가기( 59 ~ 69 , 111 ~ 116 line)</a>

---

<h3><b>✔ 이론 정리 ✔</b></h3>

## Socket IO란?

> Socket.IO는 자바스크립트를 이용하여 브라우저 종류에 상관없이 실시간 웹을 구현할 수 있도록 한 기술

**종류**
* Polling
* Long Polling
* Streaming

<h3><b>❓ Polling ❓</b></h3>

클라이언트에서 **일정 주기마다 요청**을 보내고 서버는 현재 상태를 바로 응답하는 방식입니다.

이 방식은 실시간으로 반영되는 것이 중요한 서비스에는 별로 좋지 않고 서버에서 변화가 없더라도 매 요청마다 응답을 내려주기 때문에 불필요한 트래픽이 발생하게 됩니다.

![polling](https://velog.velcdn.com/images%2Fswhan9404%2Fpost%2F27a7c669-3325-4f4e-a185-aaff6a8a7e1e%2Fimage-20210902171525444.png)

<h3><b>❓ Long Polling ❓</b></h3>

클라이언트에서 요청을 보내고 서버에서는 이벤트가 발생했을 때 응답을 내려주고 **클라이언트가 응답을 받았을때 다시 다음 응답을 기다리는 요청**을 보내는 방식입니다.

실시간 반응이 가능하고 polling에 비해서 불필요한 트래픽은 유발하지는 않지만 오히려 이벤트가 잦다면 순간적으로 과부하가 걸리게 됩니다.

![longPolling](https://velog.velcdn.com/images%2Fswhan9404%2Fpost%2Fb11ba650-7e11-4773-b6e9-85cb62082a38%2Fimage-20210902171551366.png)

<h3><b>❓ Streaming ❓</b></h3>

이벤트가 발생했을때 응답을 내려주는데 응답을 완료시키지 않고 **계속 연결을 유지**하는 방식입니다.

Long Polling에 비해 응답마다 다시 요청을 하지 않아도 되므로 효율적이지만, 연결 시간이 길어질수록 연결의 유효성 관리의 부담이 발생합니다

![streaming](https://velog.velcdn.com/images%2Fswhan9404%2Fpost%2F671aa9e0-2819-44d9-bb18-a0c9fdf0ca36%2Fimage-20210902171613345.png)

---

<h3><b>📑참고 문헌📑</b></h3>
<a href="https://velog.io/@swhan9404/SocketIO">
SocketIO 와 웹소켓
</a>