- tanstack-query의 useinfiniteQuery를 이용해서 데이터 불러오기 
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

- intersectionObserver를 이용해서 해당 타켓이 보일때 fectchNextPage 함수를 호출하여 데이터를 가져오도록 하였습니다.
interserctionObser는 커스텀훅으로 만들었습니다.
```javascript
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


```javascript
```