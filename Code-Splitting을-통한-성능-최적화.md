# Code Splitting을 통한 성능 최적화

<h3><b>🎫 문제 상황 🎫</b></h3>

> 간헐적인 이미지 엑박현상이 발생하였다.

![xbox](https://user-images.githubusercontent.com/55970155/163032716-022bc983-5f80-476b-960c-a02a234c2bc9.png)


---

<h3><b>🔎 문제 접근 🔎</b></h3>

📃 가설 1 📃
<details>
    <summary>
        <b>내 로컬컴퓨터의 설정문제이다? </b>
    </summary>
    <br>접근방법.1 : 브라우저의 설정 문제를 바꿔본다.
    <br>접근방법.2 : 팀원의 컴퓨터에도 동일한 현상이 나타나는가? Yes 👌
    <br><b>결론</b> : No ❌
</details>

📃 가설 2 - 구글링 📃
<details>
    <summary>
        <b>구글은 크롬 83부터 보안상의 이유로 비HTTPS (http://로 시작하는 주소) 소스를 점진적으로 차단해오고 있다 </b>
        <br><b>때문에 이미지 엑박이 나타나는 것인가?</b>
    </summary>
    <br>접근방법 : S3에 업로드한 이미지의 URL이 비HTTPS 인가? No ❌
    <br><b>결론</b> : No ❌
</details>

📃 가설 3 - 구글링 📃
<details>
    <summary>
        <b>이미지 로드 방법에 있어 잘못된 코드를 작성했나?</b>
    </summary>
    <br>접근방법 : 

 `<img src='./images/mypic.png alt='mypic' />`

와 같은 img 태그 사용 방법을

`import mypic from './images/mypic.png'`

`.. (중략)`

`<img src={mypic} alt='mypic' />`
로 변경한다.

    <br><b>결론</b> : 일부만 적용됨 🔺, URL을 문자열로 받아와 넣기때문에 import하여 사용하는 법과는 다르다. Static 이미지의 경우 문제 해결됨
</details>

📃 가설 4 - 추측 📃

<details>
    <summary>
        <b>이미지를 너무 많이 불러온다! 프로젝트카드, 프로필카드, 프로젝트모달, 프로필 모달까지.!</b>
        <br><b>프로젝트카드, 프로필카드, 프로젝트모달, 프로필 모달까지.!</b>
        <br><b>때문에 이미지 엑박이 나타나는 것인가?</b>
    </summary>
    <br>접근방법 : 많이 불러오는 이미지를 효율적으로 부하를 줄여보자! 어떤 방법이 있을까❓
    <br>❗ Code Splitting을 이용해 컴포넌트를 렌더링 시점에 비동기적으로 불러오도록 해본다.
    <br><b>결론</b> : Yes 👌, 이미지가 정상적으로 불러와진다.

<b>이미지 유실율 자체 테스트 결과</b>
<table border="1">
	<th>적용 전</th>
	<th>적용 후</th>
	<tr><!-- 첫번째 줄 시작 -->
	    <td>42/260개 유실</td>
	    <td>16%</td>
	</tr><!-- 첫번째 줄 끝 -->
	<tr><!-- 두번째 줄 시작 -->
	    <td>5/260개 유실</td>
	    <td>2%</td>
	</tr><!-- 두번째 줄 끝 -->
    </table>
</details>



---

<h3><b>👍 해결 방법 👍</b></h3>

react-loadable 라이브러리 사용

1️⃣ 페이지 단위 컴포넌트를 불러올 시, code Splitting을 이용해 컴포넌트를 렌더링 시점에 비동기적으로 불러오도록 해본다.

> Pages/index.js
```
import React from "react";
import Loadable from "react-loadable";
import Spinner from "../Components/Organisms/Spinner";

const Loading = () => {
    return (
        <Spinner/>
    );
  };

  export const 페이지_컴포넌트1 = Loadable({
    loader: () => import("./Survey"),
    loading: Loading,
  });

  export const 페이지_컴포넌트2= Loadable({
    loader: () => import("./Survey"),
    loading: Loading,
  });

...
```
<a href="https://github.com/teaming-project-team3/teaming_frontend/blob/master/src/pages/index.js">상세코드 바로가기(1~75 line)</a>

2️⃣ 부하가 많은 main component에서 보여지는 컴포넌트를 제외한, 

설문조사 모달, 프로젝트 모달, 프로필 모달 부분을 splitting하여 import한다.

> Main.js
```
import { Survey, ProjectDetailModal, UserDetailModal } from "../pages"
```
<a href="https://github.com/teaming-project-team3/teaming_frontend/blob/master/src/pages/Main.js">상세코드 바로가기(16 line)</a>

---

<h3><b>✔ 이론 정리 ✔</b></h3>

## 코드 스플리팅이란?

앱의 규모가 커짐에 따라 Bundling 되어 제공되는 파일의 사이즈도 커지게 됨으로써 앱의 로딩 속도가 느려지게 된다. 
<br>이러한 문제를 해결하기 위해 Code Splitting을 적용하여 현재 필요한 모듈만 로딩(lazy-load) 되도록 하여 성능을 향상시킬 수 있다.

![codeSplitting](https://jamie.build/img/react-loadable-component-splitting.png)

<h3><b>❓ Code Splitting in React ❓</b></h3>

React에서 Code Splitting을 적용하기 위해서는 React 16.6.0+버전을 사용하는 경우 React.lazy 또는 Loadable Component를 사용할 수 있다. 
> 티밍 react -v 17.0.2

<h3><b>❓ React.lazy VS Lodable ❓</b></h3>

![lazyVSloadable](https://user-images.githubusercontent.com/55970155/163004685-3320dae3-3c13-4b18-9fba-22ecd0f22a3d.PNG)

---

<h3><b>📑참고 문헌📑</b></h3>
<a href="https://gloriajun.github.io/frontend/2019/04/11/react-code-splitting.html">
(React) code splitting을 이용하여 번들된 파일 최적화 하기
</a>