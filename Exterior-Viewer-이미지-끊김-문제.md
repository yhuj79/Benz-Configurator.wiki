### 문제 상황

차량의 외관 뷰어(Exterior Viewer)에서 사용자가 마우스로 차량을 회전시키면, 이미지를 불러오는 시간이 지연되어 화면이 끊기거나 차량이 잠시 보이지 않는 현상이 발생한다. 이러한 문제는 사용자 경험을 저해하여, 자연스럽고 매끄러운 차량 회전을 구현하는 데 어려움을 주게 된다.

### 원인

차량을 회전시킬 때 각도(degree)에 따라 이미지가 동적으로 변경되는데, 이미지를 매번 로드해야 되기 때문에 불러오는 과정에서 딜레이가 발생했다. 즉, 차량의 각도에 맞는 이미지가 미리 로드되지 않아 사용자가 회전할 때마다 이미지 로딩이 지연되면서 깜박이거나 잠시 비는 현상이 나타난 것이다.

### 해결책

이 문제를 해결하기 위해 프리 로딩(Image Pre Loading) 기법을 도입하였다. 이미지 프리 로딩 (Image Pre Loading)은 사용자가 실제로 요청하기 전에 미리 이미지를 다운로드하여 캐시에 저장하는 웹 성능 최적화 기술이다. 이를 통해 차량이 회전할 때 각도에 맞는 이미지가 즉시 출력되어 화면이 끊기지 않고 자연스럽게 전환된다.

구체적으로, preloadImages 함수를 사용하여 차량의 다양한 각도에 해당하는 이미지를 컴포넌트가 렌더링되기 전에 모두 로드한다. useEffect 내에서 해당 데이터를 기반으로 이미지를 미리 로드한 후, 모든 이미지가 로드된 뒤에야 뷰어가 렌더링되도록 처리하였다. 이렇게 하여 차량 회전 시 즉각적으로 이미지를 보여줄 수 있도록 개선하였다.

<div>
    <img align=top src=https://raw.githubusercontent.com/yhuj79/Benz-Configurator/main/client/src/assets/readme/1.png width=400>
    <img align=top src=https://raw.githubusercontent.com/yhuj79/Benz-Configurator/main/client/src/assets/readme/2.png width=400>
</div>

<br>

이 방식은 이미지 끊김 개선에는 효과적이지만, 많은 양의 이미지를 로딩 후 뷰어를 렌더링하기 때문에 초기 로딩이 길다는 단점이 있다.

[Pre Loading 추가 개선 사항](https://github.com/yhuj79/Benz-Configurator/wiki/%08Pre-Loading-%EC%86%8D%EB%8F%84-%EB%AC%B8%EC%A0%9C)

[React에서 이미지 Pre Loading 처리 테스트해 보기](https://yhuj79.github.io/React/240608)

[preloadImages.js](https://github.com/yhuj79/Benz-Configurator/blob/main/client/src/utils/preloadImages.js)