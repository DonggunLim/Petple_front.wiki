Petple 프로젝트는 모바일 환경을 우선으로 UI를 구성했습니다. 모바일에서는 페이지네이션보다 무한 스크롤 방식이 사용자 경험 측면에서 더 적합하다고 판단해 이를 구현하게 되었습니다. 기존에 `Intersection Observer`를 사용해본 경험이 있었고, 이번 프로젝트에서는 `tanstack-query`를 사용하고 있었기 때문에 
무한 스크롤 구현에 useInfiniteQuery를 사용하여 데이터 패칭 및 캐싱을 이용하였습니다.


## useInfiniteQuery + Intersection Observer 기반 무한스크롤 UI 구현 

```javascript
const { data: posts, fetchNextPage } = useInfinityQuery({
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

Intersection Observer를 활용해 목록의 마지막 요소가 뷰포트에 진입했을 때 fetchNextPage를 호출하도록 구성하였고, 이를 useInfiniteScroll 커스텀 훅으로 만들어 유지보수성을 높였습니다.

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

targetRef를 게시글 목록의 마지막 요소에 연결하여, 스크롤이 해당 위치에 도달하면 자동으로 다음 데이터를 로드합니다.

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

## 백엔드 페이지네이션 설계

프론트엔드는 UI 렌더링에만 집중할 수 있도록, `posts` 배열과 함께 `pageInfo` 객체를 포함해 응답을 구성했습니다. 이를 통해 추가적인 클라이언트 계산 없이 현재 페이지 / 다음 페이지 정보를 바로 활용할 수 있도록 구성했습니다.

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
이 구조 덕분에 프론트엔드에서는 getNextPageParam에 pageInfo.nextPage만 지정하면 간단히 무한스크롤 로직 구현이 가능했습니다.

## 만났던 이슈

### queryKey로 인한 중복 요청 문제

초기에는 `useInfiniteQuery`의 `queryKey`에 `"posts"`만 등록되어 있었고, 페이지별 캐싱을 좀 더 명확하게 하기 위해 `page` 값을 포함한 queryKey를 동적으로 생성하려고 했습니다.

```javascript
// utiles.js
export const getPostQueryKey = (page: number) => {
    return ["posts", [number.toString()]];
} 
```

그러나 아래와 같은 방식으로 구현했을 때, 첫 번째 데이터 패칭 이후 추가 데이터를 불러올 때도 계속 1페이지 데이터가 반복 요청되는 문제가 발생했습니다.

```javascript
const [page, setPage] = useState<number>(1);
const {} = useInfiniteQuery({
     queryKey: getPostQueryKey(page),
     // ....
})
```
이유를 조사해보니, tanstack-query는 queryKey가 변경될 때마다 자동으로 refetch를 수행하고 있었고, useInfiniteQuery는 내부적으로 getNextPageParam을 통해 페이지 정보를 관리하기 때문에, queryKey에 페이지 정보를 따로 포함할 필요가 없다는 점을 확인하게 되었습니다.

결국 queryKey는 고정된 "posts"만 사용하고, 페이지 추적은 getNextPageParam으로만 처리하는 방향으로 로직을 수정하여 문제를 해결했습니다.



***

이번 구현을 통해서 UI/UX 중심의 기능 설계부터 클라이언트-서버 간 데이터 흐름 제어까지 전체 구조를 고려한 개발 경험을 할 수 있었습니다.
