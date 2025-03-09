### useSuspenseQuery hook을 이용한 로딩처리
 
- useSuspenseQuery와 Suspense 컴포넌트를 활용하여 비동기 데이터 로딩 시 로딩 상태를 최적화하고, 불필요한 isLoading 상태 관리 없이 간결한 UI렌더링을 제공하였습니다.
<br>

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
<br>

***
<br>

### invalidateQueries 데이터 최신화 및 좋아요 API 디바운싱 처리

- 커뮤니티 기능에서 게시물 디테일 페이지의 특정 데이터가 변경될 때 invalidateQueries를 활용하여 최신 상태로 유지하도록 처리하였습니다.
이로 인해 좋아요 및 댓글 기능에서 항상 최신 데이터를 반영할 수 있도록 하였습니다.
하지만, 좋아요 버튼이 빠르게 여러 번 눌릴 경우 API 호출이 과다하게 발생하는 문제가 있었습니다.
이를 해결하기 위해 useDebounce를 활용하여 API 호출을 디바운싱 처리하여 불필요한 요청을 줄였습니다.

<br>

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
### useDebounce 훅을 활용한 디바운싱 처리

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