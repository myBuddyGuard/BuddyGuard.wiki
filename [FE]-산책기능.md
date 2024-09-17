지도 구현하기

터치 화면 스크롤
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