## 지도 구현하기
https://developer.mozilla.org/ko/docs/Web/API/Geolocation_API/Using_the_Geolocation_API


## 터치 화면 스크롤
- `scroll-snap-type: x mandatory;`
  
- `-webkit-overflow-scrolling: touch;`
```ts
const StyledSlideWrapper = styled.div`
  margin-top: 1rem;
  display: flex;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  -webkit-overflow-scrolling: touch;
  width: 100%;
  height: 80%;
`;
```

# CSS Positioning: `left` 와 `transform`

CSS에서 요소를 정확히 중앙에 위치시키는 것은 때때로 직관적이지 않을 수 있습니다. 이 문서에서는 `left` 속성과 `transform` 속성을 사용하여 요소를 수평으로 정렬하는 방법을 설명합니다.

### 시각적 예시
<img src="https://github.com/user-attachments/assets/7798a7c8-03e6-446e-89d6-8c492ddebe5f" width=550/>
<img src="https://github.com/user-attachments/assets/5ef625f3-c96b-4f09-9d62-2f1373e83fe0" width=300/>

세 가지 다른 CSS 설정의 결과를 볼 수 있습니다.
1. 파란 박스: `left: 0`
2. 빨간 박스: `left: 50%`
3. 초록 박스: `left: 50%`와 `transform: translateX(-50%)`

### 상세 설명

#### 1. `left: 0`
- 요소를 부모 컨테이너의 왼쪽 끝에 위치시킵니다.
- 예상대로 작동하며, 요소의 왼쪽 가장자리가 부모의 왼쪽 끝과 일치합니다.

#### 2. `left: 50%`
- 요소의 왼쪽 가장자리를 부모 컨테이너의 중앙에 위치시킵니다.
- 하지만 **요소의 중심은 중앙선보다 오른쪽에 있게 됩니다.**
(이 부분을 캐치를 못하여 중앙에 위치시킨다고 생각했습니다.)

#### 3. `left: 50%`와 `transform: translateX(-50%)`
- 요소의 중심을 부모 컨테이너의 중앙선과 정확히 일치시킵니다.
- `left: 50%`로 요소의 왼쪽 가장자리를 중앙에 위치시킨 후,
- `transform: translateX(-50%)`로 요소를 왼쪽으로 자신의 너비의 절반만큼 이동시킵니다.

#### 코드 예시

```css
.parent {
  position: relative;
  width: 300px;
  height: 200px;
}

.left-0 {
  position: absolute;
  left: 0;
}

.left-50-percent {
  position: absolute;
  left: 50%;
}

.centered {
  position: absolute;
  left: 50%;
  transform: translateX(-50%);
}
```

### 왜 `transform`이 필요한가?

`left` 속성만으로는 **요소의 크기를 고려하지 않습니다.** `transform: translateX(-50%)`를 추가로 사용하면 요소의 크기에 관계없이 정확한 중앙 정렬을 할 수 있습니다.

#### 성능 고려사항

- `transform`은 GPU 가속을 받아 성능상 이점이 있습니다.
- `position: absolute`와 `left`를 사용하여 대략적인 위치를 잡고, `transform`으로 미세 조정을 하는 방식이 효율적입니다.

이 방식을 사용하면 레이아웃 재계산(리플로우)을 최소화하면서 정확한 중앙 정렬을 달성할 수 있습니다.

