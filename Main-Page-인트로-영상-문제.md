### 문제 상황

초기에 메인 페이지에 백그라운드로 삽입할 인트로 화면은 gif 파일을 사용하여 적용할 예정이였다.

```html
<img alt="intro" src={require("../../assets/main/intro.gif")} />
```

하지만 gif로 사용하다보니 화질과 프레임 측면에서 아쉬운 부분이 생겨 mp4 파일을 사용하기로 계획을 수정했다. muted, autoPlay, loop 옵션을 통해 백그라운드로 반복 재생되게끔 설정했다.

```html
<video muted autoPlay loop>
    <source src={...} type="..." />
</video>
```

PC 브라우저에서는 정상적으로 작동했으나, iOS 환경에서 영상이 출력되지 않고 검은 화면으로 나오는 현상이 발생했다.

<img align=top src=https://github.com/user-attachments/assets/3845aa63-3c5f-4fa5-b0b4-ccb8e9878ed8 height=300>

### 원인

iOS 환경에서는 웹 페이지에서 비디오가 자동 재생되려면 몇 가지 제약이 있다. 특히, iOS Safari 브라우저는 사용자 상호작용 없이 자동 재생되는 미디어에 대해 엄격한 제한을 두고 있으며, 기본적으로 비디오 요소에 playsInline 속성이 없을 경우 전체 화면에서만 재생을 시도하게 된다. 이러한 경우 비디오는 로드되지만, 화면에는 검은색으로 표시될 수 있다. 이로 인해 iOS 장치에서 비디오가 재생되지 않는 현상이 발생한 것이다.

이와 유사한 예시로, 롤렉스 홈페이지에서도 autoPlay, loop, playsInline을 통해 video를 실행하고 있는 것을 확인할 수 있다.

<img align=top src=https://github.com/user-attachments/assets/87a84656-723c-47cd-abe2-4a622e57c5f6 height=300>

이는 프로젝트에서 구현하고자 하는 인트로 영상 구조와 거의 흡사하다.

### 해결책

playsInline 속성을 추가하여, 비디오가 인라인으로 재생되도록 설정하면 iOS에서도 정상적으로 비디오가 출력된다. 이를 통해, 사용자가 명시적으로 상호작용하지 않아도 자동 재생이 가능해진다.

```html
<video muted autoPlay loop playsInline className="m-auto w-full h-[84%] object-cover">
    <source src={require("../../assets/main/intro.mp4")} type="video/mp4" />
</video>
```

<div>
    <img align=top src=https://raw.githubusercontent.com/yhuj79/Benz-Configurator/main/client/src/assets/readme/7.png height=300>
    <img align=top src=https://raw.githubusercontent.com/yhuj79/Benz-Configurator/main/client/src/assets/readme/9.png height=300>
</div>