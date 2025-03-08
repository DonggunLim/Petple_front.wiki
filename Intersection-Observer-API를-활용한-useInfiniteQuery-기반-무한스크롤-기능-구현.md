Intersection Observer API를 활용하여 useInfiniteQuery 기반 무한 스크롤 기능을 구현하였습니다.

<br>

```javascript
const { data: posts, fetchNextPage } = useInfiniteQuery({
    queryKey: ["posts"],
    queryFn: ({ pageParam }) => getPosts(pageParam),
    select: (data) => {
      const posts = data.pages.map((page) => page.posts);
      const flattedPosts = posts.flat();
      return flattedPosts;
    },
    initialPageParam: 1,
    getNextPageParam: ({ pageInfo }) => pageInfo.nextPage,
  });
```

<br>

Intersection Observer API를 활용하여 마지막 요소가 화면에 나타날 때 fetchNextPage를 호출하여 데이터를 불러오도록 구현하였습니다.
이를 위해 useInfinityScroll 커스텀 훅을 만들어 재사용성을 높였습니다.

<br>

```javascript
// useInfinityScroll.ts
const useInfinityScroll = ({ cb, observerOptions }: UseInfinityScrollProps) => {
  const targetRef = useRef(null);

  const observerCallback: IntersectionObserverCallback = useCallback(
    (entries) => {
      const { isIntersecting } = entries[0];
      if (isIntersecting) {
        cb();
      }
    },
    [cb]
  );

  useEffect(() => {
    if (!targetRef.current) return;
    const observer = new IntersectionObserver(
      observerCallback,
      observerOptions
    );
    observer.observe(targetRef.current);

    return () => {
      if (targetRef.current) {
        observer.unobserve(targetRef.current);
      }
    };
  }, [observerCallback]);

  return { targetRef };
};

export default useInfinityScroll;
```

<br>
targetRef를 목록의 마지막 요소에 적용하여, 스크롤이 해당 요소에 도달하면 자동으로 새로운 데이터를 로드할 수 있도록 구현하였습니다.
<br>


```javascript
<section className={styles.wrapper}>
    <ul className={styles.post_container} ref={postContainerRef}>
        {posts?.map((post: PostItem) => (
          <Post post={post} key={`community-post-${post._id}`} />
        ))}
        <div ref={targetRef}></div>
    </ul>
    <FloatingButton />
</section>
```