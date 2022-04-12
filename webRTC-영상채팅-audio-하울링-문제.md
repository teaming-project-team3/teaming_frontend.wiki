# webRTC 영상채팅 audio 하울링 문제

<h3><b>🎫 문제 상황 🎫</b></h3>

> 비디오는 잘 나오는데, 오디오가 하울링이 발생한다!

![projectRoomCapture](https://user-images.githubusercontent.com/55970155/163008323-a469acb6-2dea-41ac-ac3e-b47c382ec1af.PNG)

---

<h3><b>🔎 문제 접근 🔎</b></h3>

📃 가설 1 📃
<details>
    <summary>
        <b>webRTC에서 받은 stream data의 audio 설정 문제?</b>
    </summary>
    <br>접근방법 : stream data의 audio 설정을 변경해본다.
    <br>어떻게? : audio 설정은 true/false의 boolean 값으로 설정이 가능하다. 변경해본다.

> UserSlider.js

```
 myStream //
          .getAudioTracks()
          .forEach((track) => (track.enabled = false));
```

<a href="https://github.com/teaming-project-team3/teaming_frontend/blob/master/src/Components/Organisms/projectRoom/UserSlider.js">상세코드 바로가기(218 ~ 220 lines)</a>
    <br><b>결론</b> : No ❌, 그냥 아무 소리가 안날 뿐
</details>

📃 가설 2 - 추측 + 구글링 📃
<details>
    <summary>
        <b> 게더의 audio가 켜져있을 시, 하울링현상이 더 심하던데.. </b>
        <br><b>혹시 내 오디오가 함께 송출되면서 발생하는 문제는 아닐까?</b>
        <br><b>구글링에도 다음과 같이 나오는걸 보니, 시도해볼만 하다</b>
        <br><a href="https://stackoverflow.com/questions/18406193/how-to-avoid-echo-and-noise-in-javascript-for-webrtc">구글링 stack_over_flow</a>
    </summary>
    <br>접근방법 : 스택오버플로우에 나온대로, 나의 video 태그에 있는 audio값을 false로 변경해보자.
    <br>태그의 muted 값을 본인일경우를 식별하는 props인 $isMee변수를 이용하여, 본인일경우 true 타인일 경우 false로 두도록 한다.
    <br><b>결론</b> : yes 👌, 오디오 하울링 문제가 깔끔하게 해결되었다.
</details>

---

<h3><b>👍 해결 방법 👍</b></h3>

video 태그의 muted 속성값을 본인일 경우 true!

1️⃣ 본인일 경우를 식별해보자

본인의 소켓id값을 프로젝트룸내 소켓id들과 비교하여, 같을 경우 본인으로 식별하고 식별 prop($isMee)을 넘겨준다.

> Components/Organisms/ProjectRoom/UserSlider.js
```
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

<a href="https://github.com/teaming-project-team3/teaming_frontend/blob/master/src/Components/Organisms/projectRoom/UserSlider.js">상세코드 바로가기(380 ~ 412 lines)</a>


2️⃣ video 태그의 muted속성값에 본인을 식별하는 prop을 넣어준다. 

> VideoChatTemp.js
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

<a href="https://github.com/teaming-project-team3/teaming_frontend/blob/master/src/pages/VideoChatTemp.js">상세코드 바로가기(14 ~ 27 lines)</a>

---

<h3><b>✔ 이론 정리 ✔</b></h3>

webRTC란 ❓ - <a href="https://github.com/teaming-project-team3/teaming_frontend/wiki/%EA%B7%B8%EB%9E%98%EC%84%9C-webRTC-%EA%B0%80-%EB%AD%90..-%EC%95%BC%3F">WIKI</a>

---

<h3><b>📑참고 문헌📑</b></h3>
<a href="https://stackoverflow.com/questions/18406193/how-to-avoid-echo-and-noise-in-javascript-for-webrtc">How to avoid echo and noise in javascript for webrtc</a>