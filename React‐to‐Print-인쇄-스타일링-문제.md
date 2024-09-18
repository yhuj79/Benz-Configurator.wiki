### 문제 상황

react-to-print을 사용하여 페이지 인쇄 기능을 구현한 상황에서, Tailwind CSS를 사용해 스타일링한 컴포넌트들이 인쇄 미리보기에서 제대로 표시되지 않는 문제가 발생했다. 특히, 화면에서의 색상, 레이아웃 등이 프린트 모드에서는 다르게 출력되거나 아예 반영되지 않는 상황이다.

<img alt="" src=https://github.com/user-attachments/assets/ccdfcbde-2b52-4e4d-a1e1-36b04e23148d width=500>

### 원인

프린트 모드와 일반 화면 모드는 서로 다른 CSS 규칙을 따른다. Tailwind CSS는 일반적으로 화면에서의 스타일을 제어하는 데 최적화되어 있으며, print 미디어 쿼리를 따로 적용하지 않으면 인쇄 시에는 기본 스타일만 반영된다. 따라서 Tailwind에서 print 관련 CSS 설정을 하지 않으면 화면과 프린트에서 서로 다른 스타일이 적용된다.

- Tailwind의 print 클래스: Tailwind에서 인쇄 전용 스타일을 지정할 수 있는 print 클래스를 활용하지 않았기 때문에, 인쇄할 때 화면과 동일한 스타일을 유지하지 못함
- ReactToPrint와 Tailwind CSS의 호환성: react-to-print는 브라우저의 인쇄 기능을 호출하는 역할만 하므로, 실제 인쇄 결과물의 스타일은 개발자가 명시적으로 설정한 CSS에 의존

### 해결책

프린트 환경에서 Tailwind CSS의 스타일이 반영되도록 print 미디어 쿼리를 사용하여 프린트 전용 스타일을 추가

```html
<h1 className="... print:text-black ...">
```

<img alt="" src=https://github.com/user-attachments/assets/ec86649b-f027-476d-b292-f33c51310bf5 width=500>