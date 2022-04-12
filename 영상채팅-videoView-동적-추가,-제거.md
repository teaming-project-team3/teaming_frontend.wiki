# 영상채팅 videoView 동적 추가, 제거

<h3><b>🎫 문제 상황 🎫</b></h3>

> 비디오뷰를 유저들이 들어올때 나갈때 추가, 제거해야하는데.. 어떤 방법으로 해야할까?

![projectRoomCapture](https://user-images.githubusercontent.com/55970155/163008323-a469acb6-2dea-41ac-ac3e-b47c382ec1af.PNG)

---

<h3><b>🔎 문제 접근 🔎</b></h3>

📃 방법 1 📃
<details>
    <summary>
        <b>쿼리셀렉터를 이용해볼까?</b>
    </summary>
    <br>구현코드
> Component/Organisms/ProjectRoom/UserSlider.js
   
```
        
        socket.on("accept_join", (dataConnection) => {
          peersNick = dataConnection.metadata.UserNick;
          peersMsg = dataConnection.metadata.statusMsg;
          const peerstatus = document.createElement("p");
          peerstatus.innerText = peersMsg;
          const peerNick = document.createElement("p");
          peerNick.innerText = peersNick;
          const nameBox = document.querySelector(".userview_name");
          nameBox.prepend(peerstatus);
          nameBox.prepend(peerNick);
        });

    ...

    socket.on("disconnecting", (peerId, userNick, streamId) => {
      const video = document.querySelectorAll("video");
      const video_box = document.querySelectorAll("video_box");
      const txt_box = document.querySelectorAll("userview_txtbox");
      const name_box = document.querySelectorAll("userview_name");
      let removeVideo;

      for (let i = 0; i < video.length; i++) {
        if (video[i].srcObject.id === streamId) {
          removeVideo = video[i];
        }
      }
      removeVideo.parentNode.remove();
    });

   ```

    
 <br><b>결론</b> : No ❌, 그런데.. querySelector는 realDOM에 접근하는 방법인데, 문제는 없는걸까?


  ```
아래의 블로그를 보니, React에서 document.querySelector를 사용하게되면, 실제 DOM의 요소를 가져오게 됨을 확인

하지만 React는 Virtual DOM을 통해 Real DOM을 그리기 때문에, React가 제어하고있는 Virtual DOM 안에 있는 요소에 접접근하 처리하는 것이 더 적합하다고 판단

  ```

    <br><a href="https://mingule.tistory.com/61">참고 블로그</a>

</details>

📃 방법 2 📃
<details>
    <summary>
        <b>리액트에서는 그럼 동적으로 뷰를 추가할 수 없는걸까? 가상돔에 접근하여 리액트스럽게 할수는 없을까?</b>
    </summary>
    <br>접근방법 : useRef 배열을 이용하여 가상돔에 접근해 뷰를 동적으로 생성해보자!
    <br>****결론**** : yes 👌, 어떻게 했는지 해결 방법을 통해 알아보자!
</details>

---

<h3><b>👍 해결 방법 👍</b></h3>


### **1️⃣ 우선 유저가 참여, 나가기시 유저의 정보를 담은 배열과 map을 이용하여 뷰을 생성해준다.**


> Component/Organisms/projectRoom/UserSlider.js
```
//map을 이용하여 유저 뷰 생성
{userList.map((data, idx)=>{
              const user = data.targetRoomObjUsers;
              const stats = data.usersStackObj;
              
              //본인만 버튼 뜨도록
              if(user.socketId===socket.id){
              return(<UserView
              userDetailShow={props.userDetailShow}
              key={user.nickName}
              idx={-1}
              $isMee
              user={user}
              stats={stats}
              cameraOn={cameraOn}
              myVideo={myVideo}
              handleCamera={handleCamera}
              handleAudio={handleAudio}
              cameraStatus={cameraOn}
              audioStatus={audioOn}
              _onMouseOver={()=>{}}
              _onMouseOut={()=>{}}
              ></UserView>)
              }else{
              //타인
              return(<UserView
              userDetailShow={props.userDetailShow}
              $isMee={false}
              key={user.nickName}
              idx={idx}
              user={user}
              stats={stats}
              cameraOn={user.video}
              myVideo={videoRef}
              _onMouseOver={props._onMouseOver}
              _onMouseOut={props._onMouseOut}
              ></UserView>)
              }
            })}

```

<a href="https://github.com/teaming-project-team3/teaming_frontend/blob/master/src/Components/Organisms/projectRoom/UserSlider.js">상세코드 바로가기(375~412 line)</a>

### **2️⃣ socket이 비동기적으로 데이터를 가져오는데.. 뷰가 아직 생성이 안되어있을땐 어떻게 하지?? 뷰를 먼저 생성하고, stream 데이터를 넣어줘야하는데..!**

> 유저 참여시 배열에 추가하며 state값을 변경해주고, reload를 유도, 뷰를 먼저생성하고 데이터를 넣어줘 보자!

```
//유저 참여시 배열에 추가하며 state값을 변경해주고, reload를 유도, 뷰를 먼저생성하고 데이터를 넣어준다.
socket.on("accept_join", async (userObjArr, usersStats) => {

      setUserList(userObjArr);
      // eslint-disable-next-line react-hooks/exhaustive-deps
      userInfo=[...userInfo, ...userObjArr];

    ...
//stream데이터를 video태그에 넣어주자!
  function addVideoStream(video, stream) {
    video.srcObject = stream;
    video.addEventListener("loadedmetadata", () => {
      video.play();
    });
  }

//유저 퇴장시 배열에서 제거! 및 state 업데이트
socket.on("leaveRoom", (leavedSocketId) => {
      removeVideo(leavedSocketId);
      --peopleInRoom;
    });

function removeVideo(leavedSocketId) {
    const newList = userInfo.filter((item)=>{
      return item.targetRoomObjUsers.socketId !== leavedSocketId;
    })

    delete pcObj.socketId;
    userInfo = newList;
    setUserList(newList);

  }

   ...

```

<a href="https://github.com/teaming-project-team3/teaming_frontend/blob/master/src/Components/Organisms/projectRoom/UserSlider.js">상세코드 바로가기(59 ~ 64, 157 ~ 160, 331 ~ 340 line)</a>


### **3️⃣ 그런데.! useRef를 이용해서 뷰에 접근해야하는데 useRef를 참여유저 수 만큼 선언해서 사용할 수 있을까?**

> useRef를 배열로 사용해보자!

```
  const myVideo = useRef();
  const videoRef = useRef([]);

   ...

  addVideoStream(videoRef.current[idx], peerStream);

```
<a href="https://github.com/teaming-project-team3/teaming_frontend/blob/master/src/Components/Organisms/projectRoom/UserSlider.js">상세코드 바로가기(32~33, 315 line)</a>

### **4️⃣ 이렇게 넣어줬는데 초기화가 되어있지 않다고?? useRef.current[i]가 null이라서 접근할 수 없다고??**

> useRef.current[i]를 초기화해주자!
```

 <div className="myStream flex rounded-[0.75rem]" ref={props.videoGrid}>
        <video
          ref={
            props.idx === -1
              ? props.myVideo
              : (el) => (props.myVideo.current[props.idx] = el)
          }
          autoPlay
          playsInline
          muted={props.$isMee}
          className="myFace h-[14.625em] rounded-[0.75rem]"
        ></video>
      </div>

```

<a href="https://github.com/teaming-project-team3/teaming_frontend/blob/master/src/pages/VideoChatTemp.js">상세코드 바로가기(19~20 line)</a>

---

<h3><b>✔ 이론 정리 ✔</b></h3>


## 가상 돔(Virtual DOM) 이란?

Virtual DOM을 사용하면 실제 DOM에 접근하여 조작하는 대신,

이를 추상화한 자바스크립트 객체를 구성하여 사용 

**✅ 실제 DOM의 가벼운 사본**

DOM의 상태를 메모리에 저장하고, 변경 전과 변경 후의 상태를 비교한 뒤
> 최소한의 내용만 반영 하는 기능 → 성능 향상

가상 DOM은 DOM의 상태를 메모리 위에 계속 올려두고,
DOM에 변경이 있을 경우 해당 변경을 반영함

![virtualDOM](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FSjw1C%2FbtrhBMKFIaQ%2FzSJrx0mIcjjvQQaVcEH8mk%2Fimg.png)

<h3><b>❓ 그래서 뭐가 좋은걸까 ❓</b></h3>

작은 규모의 레이아웃(리플로우)이 여러번 발생하는 것보다

큰 규모의 레이아웃이 한 번 발생하는 것은 성능상의 큰 차이를 나타내고

리액트는 위와 같은 얕은 비교와 일괄 돔 업데이트 방식을 이용해 성능 향상을 이끈다.

---

<h3><b>📑참고 문헌📑</b></h3>
<a href="https://dev-cini.tistory.com/11">
[React] 가상돔 Virtual DOM이란?
</a>
<br>
<a href="https://mingule.tistory.com/61">
React에서의 querySelector, 잘 쓰고 있는 걸까?(feat. Ref)
</a>
<br>
<a href="https://velog.io/@uknowsj/useRef-%EB%B0%B0%EC%97%B4%EB%A1%9C-%EC%B4%88%EA%B8%B0%ED%99%94">
useRef 배열로 초기화
</a>