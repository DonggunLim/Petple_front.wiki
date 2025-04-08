## tanstack-query를 사용한 이유

Petple 프로젝트는 부트캠프 마지막 단계에서 진행한 협업 프로젝트로, 커뮤니티 기능 구현 중 다수의 비동기 요청과 복잡한 상태 관리 문제에 직면했습니다.
예를 들어, 댓글·대댓글·좋아요 기능은 각각 별도의 API 호출이 필요했고, 사용자 행동에 따라 UI를 갱신하거나 최신 데이터를 즉시 반영해야 했습니다.

처음에는 axios와 useState를 활용한 상태 관리로 구현했지만, 다음과 같은 한계가 있었습니다:

- 중복되는 코드가 많아져 유지보수가 어려움
- 비즈니스 로직이 컴포넌트에 얽혀 팀원 간 이해도 저하

이러한 문제를 해결하기 위해 학습했던 tanstack-query를 도입했습니다.
데이터 캐싱과 자동 리패칭을 통해 항상 최신 상태를 유지하고,
불필요한 상태 관리 코드를 제거하여 코드를 간결하게 정리할 수 있었습니다.

## useSuspenseQuery 이용한 로딩처리

기존에는 데이터 요청마다 isLoading 상태를 수동으로 관리했지만, Suspense 기반 로딩 흐름으로 전환하여 로딩 UI를 분리하여 코드 구조가 간결해졌습니다. 

```javascript
const { data: post } = useSuspenseQuery({
    queryKey: ["Post", postId],
    queryFn: () => postId && getPostById(postId),
  });
```
```javascript
// routes.js
<Suspense fallback={<Loading />}>
    <PostDetailPage />
</Suspense>
```

PostDetailPage뿐만 아니라, 게시글 작성 페이지, 댓글 목록 컴포넌트 등 다양한 페이지, 컴포넌트에서 동일한 방식으로 적용해 **일관된 UX와 코드 구조를 유지**할 수 있었습니다.
<br>

## invalidateQueries를 활용한 데이터 최신화 및 좋아요 기능 최적화

게시글 상세 페이지에서는 **좋아요, 댓글, 대댓글 등 사용자 인터랙션**으로 인해 데이터가 **빈번하게 변경**되는 상황이 많았습니다. 사용자의 행동 직후, **즉시 최신 데이터를 반영하는 UX**가 필요하다고 판단했습니다.

이를 위해 `useMutation`과 `invalidateQueries`를 조합하여, 좋아요 등 액션 성공 시 관련 데이터를 **자동으로 최신화**하도록 처리했습니다.

```javascript
const inValidateQuery = () =>
    qc.invalidateQueries({ queryKey: ["Post", postId] });

const { mutate: updateLikesMutate } = useMutation({
    mutationFn: updateLikes,
    onSuccess: () => {
      inValidateQuery();
      ...
    },
    ...
  });
```
### 좋아요 기능에 Debounce 적용으로 중복 요청 방지
게시글에 좋아요를 누를 때, 사용자가 빠르게 여러 번 클릭하면 동일한 API가 **짧은 시간 내 반복적으로 호출되는 문제**가 발생했습니다.  
이러한 불필요한 api요청은 서버 부하를 유발할 수 있고, 실제로 중복된 요청으로 인해 좋아요 수가 이상하게 표시되는 등의 버그가 있었습니다.

이를 해결 하기위해, 직접 react의 useState, useEffect hook을 이용해서 useDebounce 훅을 사용하여 반복된 요청을 무시하고 한번의 요청만 이루어 지도록 개선했습니다.

```javascript
// useDebounce
import { useCallback, useEffect, useRef } from "react";

const useDebounce = (cb: () => void, time = 500) => {
  const timer = useRef<number>(null);

  useEffect(() => {
    return () => {
      if (timer.current) {
        clearTimeout(timer.current);
      }
    };
  }, []);

  return useCallback(() => {
    if (timer.current) {
      clearTimeout(timer.current);
    }
    timer.current = window.setTimeout(() => {
      cb();
    }, time);
  }, [cb, time]);
};

export default useDebounce;

```

```javascript
// LikeButton.tsx
const LikeButton = ({
  likes,
  currentLikeStatus,
  handleClickLike,
}: LikeButtonProps) => {
  const debouncedHandleClickLike = useDebounce(handleClickLike);

  return (
    <div className={styles.like_button_wrraper}>
      <div onClick={debouncedHandleClickLike} className={styles.like_button}>
        {currentLikeStatus ? <LikeActiveIcon /> : <LikeIcon />}
        <span>{likes.length}명이 게시글을 좋아합니다.</span>
      </div>
    </div>
  );
};
```


tanstack-query를 사용하면서, 중복되는 상태 관리 코드를 줄이고 데이터 최신화 흐름을 더 쉽게 제어할 수 있었던 점이 인상 깊었습니다. 특히 로딩 처리나 리패칭 같은 부분에서 UX를 자연스럽게 개선할 수 있다는 걸 직접 사용해보면서 tanstack-query 필요성에 대해서 체감했습니다,  

물론 아쉬운 점도 있었습니다. `staleTime`, `gcTime` 같은 캐싱 관련 옵션을 깊이 생각하지 않고 썼을 때, 의도하지 않게 오래된 데이터가 남아있는 상황이 생기기도 했습니다. 이런 경험 덕분에 데이터 흐름 자체를 그저 가져와서 보여주기만 하면된다는 것에 끝나지 않고, 상황에 맞게 설계 할 수 있어야 한다는 것을 느꼈습니다.

<br>