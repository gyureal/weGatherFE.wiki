
## createStore is deprecated
<img width="753" alt="image" src="https://github.com/gyureal/weGatherFE/assets/78974381/60347b74-0207-4fc6-a42f-69b6b5f1178f">

- redux의 4버전 이후로, createStore 가 deprecated 되었습니다.
- redux는 redux의 상위 버전인 redux-toolkit 을 출시하였고, redux의 createStore 보다 redux-toolkit의 `configureStore()`의 사용을 권장합니다.
- 찾아보니, redux-toolkit이 redux 보다 더 편하게 상태관리를 도와준다고 하니, 이번 프로젝트 에서는 redux-toolkit 을 사용해 보겠습니다.
- 참고 
   - [Redux-Redux-Toolkit-알아보기](https://velog.io/@sweet_pumpkin/%EB%AC%B4%EC%9E%91%EC%A0%95%EB%94%B0%EB%9D%BC%ED%95%98%EA%B8%B0-%EC%B5%9C%EA%B3%A0-%EB%A6%AC%EB%8D%95%EC%8A%A4%EC%95%BC-%EA%B3%A0%EB%A7%99%EB%8B%A4-Redux-Redux-Toolkit-%EC%95%8C%EC%95%84%EB%B3%B4%EA%B8%B0)
   - [화해 기술블로그 redux-toolkit](https://blog.hwahae.co.kr/all/tech/6946)


## redux toolkit의 createReduxThunk 에러처리
- https://velog.io/@raejoonee/createAsyncThunk
- createReduxThunk 는 항상 성공 상태를 반환하기 때문에 에러 처리를 위해 특별한 처리가 필요했다.