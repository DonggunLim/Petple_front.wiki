### 무한스크롤 기능 구현 

Intersection Observer API를 활용하여 useInfiniteQuery 기반 무한 스크롤 기능을 구현하였습니다.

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

<br>

### 백엔드 데이터 설계

무한 스크롤에 필요한 데이터는 백엔드에서 미리 페이지네이션을 구성하여 제공하므로, 프론트엔드는 UI 렌더링에만 집중할 수 있도록 API를 설계하였습니다.
백엔드는 pageInfo 객체를 함께 제공하여, 프론트엔드에서 추가적인 데이터 가공 없이 페이지네이션 정보를 활용할 수 있도록 최적화하였습니다.

```javascript
// PostController.getPosts
async getPosts(req, res, next) {
    const page = Number(req.query.page) ?? 1;
    const limit = Number(req.query.limit) || 3;
    try {
      const [posts, totalPostsCount] = await PostService.getPosts(page, limit);
      const totalPage = Math.ceil(totalPostsCount / limit);
      const pageInfo = {
        totalPage,
        currentPage: page,
        nextPage: page + 1 > totalPage ? null : page + 1,
        prevPage: page - 1 === 0 ? page : page - 1,
      };
      return res.status(200).json({ success: true, pageInfo, posts });
    } catch (error) {
      next(error);
    }
  }
```

### [추가적으로 시도해본것]

현재 useInfiniteQuery의 키가 posts만 등록되어 있어, 페이지네이션 정보를 queryKey에 추가하여 데이터 캐싱과 패칭을 최적화하려고 했습니다. 이를 위해 함수를 만들어 queryKey를 동적으로 생성했지만, 첫 번째 데이터 패칭 이후 추가 데이터 패칭 시 첫 번째 페이지의 데이터가 다시 패칭되는 문제가 발생했습니다.

원인을 찾아보니, tanstack-query에서 queryKey가 변경될 때마다 자동으로 리패치를 수행하기 때문에 중복 요청이 발생했던 것이었습니다. 추가로 조사해보니, useInfiniteQuery는 내부적으로 getNextPageParams를 이용해 페이지 정보를 관리하므로, queryKey에 별도로 페이지 정보를 포함할 필요가 없다는 점을 확인했습니다.

```javascript
// utiles.js
export const getPostQueryKey = (page: number) => {
    return ["posts", [number.toString()]];
} 
```

```javascript
const [page, setPage] = useState<number>(1);
const {} = useInfiniteQuery({
     queryKey: getPostQueryKey(page),
     // ....
})
```




