### 문제 상황

Configuration Page의 초기 로딩이 굉장히 오래 걸린다. 인터넷 환경이 안 좋은 경우 더욱 길어지고, 무한 로딩에 가까운 증상까지 나타났다.

<img align=top src=https://raw.githubusercontent.com/yhuj79/Benz-Configurator/main/client/src/assets/readme/12.gif>

### 원인

[Exterior Viewer 이미지 끊김 문제](https://github.com/yhuj79/Benz-Configurator/wiki/Exterior-Viewer-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EB%81%8A%EA%B9%80-%EB%AC%B8%EC%A0%9C)

차량 회전 시 끊김 없이 즉각적으로 이미지를 보여줄 수 있도록 이미지를 캐시에 미리 저장하는 Pre Loading 방식을 사용한다. 기획 당시에는 무결하게 모든 이미지의 Pre Loading을 완료한 이후 Configuration Page를 보여지게끔 하고 싶어서 초기 로딩이 어느 정도 있을 것이라는 예측은 하고 있었다. 하지만 이러한 로딩 방식은 아무래도 긍정적인 사용자 경험에 크게 도움이 되지 않는 듯 하다.

### 해결책

현실적인 개선점을 찾은 것으로, 로딩이 끝나자마자 나타날 기본 값 Exterior, Interior, Option 이미지에 한해서만 기존의 Pre Loading 방식으로 불러오고, 이 작업이 완료되면 페이지를 출력한다. 그 이후 백그라운드로 나머지 이미지를 Pre Loading 해놓는 방식이다.

<div>
  <img align=top src=https://raw.githubusercontent.com/yhuj79/Benz-Configurator/main/client/src/assets/readme/13.gif>
  <br><br>
</div>

이는 사용자의 인터넷 환경에 따라 다소 차이가 있을 수 있지만, 이전의 적용 방식보다는 훨씬 개선된 것으로 보여진다.

[Configuration.jsx](https://github.com/yhuj79/Benz-Configurator/blob/main/client/src/pages/Configuration.jsx)

[preloadImages.js](https://github.com/yhuj79/Benz-Configurator/blob/main/client/src/utils/preloadImages.js)