# UI 공통 컴포넌트 설계 및 개발

## Accordion Component
[🔗 코드 위치](https://github.com/DonggunLim/Petple_front/tree/main/src/components/UI/Accordion)

---

## ChipsInput Component
ChipsInput 컴포넌트는 **커뮤니티 게시글 작성 시 태그 입력**을 담당하는 **공통 컴포넌트**입니다.  
재사용성을 높이기 위해 별도로 분리하여 구현하였습니다.

현재 프로젝트에서는 `react-hook-form`을 사용하고 있으며,  
**커스텀 input 컴포넌트의 값 관리를 어떻게 해야 할지 고민**이 있었습니다.  
이를 조사한 결과, `react-hook-form`에서 `Controller` 컴포넌트를 제공한다는 것을 알게 되었고,  
이를 활용하여 `input` 값을 제어하도록 구현하였습니다.  

덕분에 **게시물 작성 및 수정 폼에서 안정적으로 사용할 수 있도록 공통 컴포넌트화**하였습니다.

[🔗 코드 위치](https://github.com/DonggunLim/Petple_front/tree/main/src/components/UI/ChipInput)

### PostForm.tsx 

```tsx
const PostForm = ({
  requestType,
  post,
  isButtonDisabled,
  onSubmit,
  onClickDelete,
}: PostFormProps) => {
  const {
    control,
    register,
    ...
  } = useForm<PostFormFields>({
    defaultValues: {
      tags: post?.tags ?? [],
      images: post?.images ?? [],
      description: post?.description ?? "",
    },
    resolver: zodResolver(postFormSchema),
    mode: "onSubmit",
  });

  return (
    <>
      <FormHeader
        onClickSubmit={handleSubmit((data) => {
          if (!isDirty) return;
          onSubmit(data);
        })}
        onClickDelete={onClickDelete}
        requestType={requestType}
        isButtonDisabled={isButtonDisabled}
      />
      <form className={styles.form}>
        <Controller
          name="tags"
          control={control}
          defaultValue={[]}
          render={({ field }) => (
            <>
              <ChipInput {...field} values={post?.tags} />
              {errors.tags && (
                <p className={styles.error}>{errors.tags.message}</p>
              )}
            </>
          )}
        />
       ...
      </form>
    </>
  );
};

export default PostForm;
```

## Toast Component
Toast 컴포넌트의 상태 관리는 `Context API`가 아닌 **`zustand`를 활용**하고 있습니다.  
그 이유는 `Context API`를 사용할 경우 **하위 컴포넌트의 불필요한 리렌더링 문제**가 발생하기 때문입니다.  
이를 해결하기 위해 두 가지 방법을 고려했습니다.

1. **전역 상태 관리 라이브러리 사용**
2. **`useSyncExternalStore` 훅을 활용하여 필요한 컴포넌트에서만 상태를 구독하도록 구현**

현재 프로젝트에서는 이미 `zustand`를 사용하고 있기 때문에 **`zustand`를 활용하여 토스트 상태를 관리**하도록 결정했습니다.

[🔗 코드 위치](https://github.com/DonggunLim/Petple_front/tree/main/src/components/UI/Toast)

---

### ToastContainer 적용
최상위 `App` 컴포넌트에서 `ToastContainer`를 주입하여 `zustand`로 관리되는 `toast` 상태를  
**전역에서 감지하고, 이를 렌더링**하는 방식으로 구현하였습니다.

```tsx
const App = () => {
  return (
    <QueryClientProvider client={queryClient}>
      <HelmetProvider>
        <Routes />
      </HelmetProvider>
      <ToastContainer />
      {import.meta.env.MODE === "development" && (
        <ReactQueryDevtools initialIsOpen={false} />
      )}
    </QueryClientProvider>
  );
};
```

### Toast Hook
사용자의 편의를 위해 toast 기능을 간편하게 호출할 수 있도록 커스텀 훅으로 만들었습니다.

```javascript
const useToast = () => {
  const { addToast, removeToast } = useToastStore();
  const timerId = useRef<number>(0);

  const toast = ({
    title,
    description,
    type,
    position,
    time = 3000,
  }: ToastType) => {
    if (timerId.current) clearTimeout(timerId.current);
    addToast({ title, description, type, position });
    timerId.current = window.setTimeout(() => {
      removeToast();
    }, time);
  };

  return { toast };
};

export default useToast;
```
