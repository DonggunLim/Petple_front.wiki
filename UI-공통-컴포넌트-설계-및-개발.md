이전 학습에서 공통 UI 컴포넌트를 직접 개발해본 경험이 있어, 이번 Petple 프로젝트에도 이를 적용하면 개발 생산성과 유지보수성을 높일 수 있다고 판단했습니다.
반복되는 UI 요소를 공통 컴포넌트로 만들고, 상황에 맞는 패턴을 활용하여 직접 구현해 적용했습니다.

# 직접 설계 및 개발한 UI 공통 컴포넌트

## Accordion Component
[🔗 코드 위치](https://github.com/DonggunLim/Petple_front/tree/main/src/components/UI/Accordion)

![petple_accordion gif](https://github.com/user-attachments/assets/eb4d7e3b-40a0-4d2f-ac55-28dc6062e5e4)

## ChipsInput Component
ChipsInput 컴포넌트는 커뮤니티 게시글 작성 시 태그 입력을 담당하는 공통 컴포넌트입니다. 

[🔗 코드 위치](https://github.com/DonggunLim/Petple_front/tree/main/src/components/UI/ChipInput)

![petple_chipsInput gif](https://github.com/user-attachments/assets/5d462a63-1999-4457-a41c-f21d8f3769c5)

### react-hook-form과 커스텀 input 연동 이슈 
프로젝트에서는 폼관리를 위해서 react-hook-form을 사용하고 있었고, ChipsInput과 같은 커스텀 input의 값을 어떻게 연결해야 하는지 문제가 있었습니다.
기존 처럼 register만으로는 제대로 동작하지 않아서 조사해보던 중 react-hook-form의 Controller 컴포넌트를 알게 됐고, 이걸 활용해 커스텀 input도 폼 상태와 안정적으로 연동되도록 만들 수 있었습니다.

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

![petple_toast gif](https://github.com/user-attachments/assets/eaf0c8b3-82d4-4b2e-86bb-018df60c7569)

Toast 컴포넌트는 Context API 대신 zustand를 사용해 상태를 관리했습니다. 처음에는 Context로 구현하려 했지만, 하위 컴포넌트가 불필요하게 리렌더링되는 문제가 있어서 전역 상태 관리 방식으로 방향을 바꿨습니다. zustand는 이미 프로젝트 내에서 사용 중이었고, 상태 구독 범위를 세밀하게 조정할 수 있어 Toast처럼 가볍고 빠르게 처리되어야 하는 UI에 적합하다고 판단했습니다.

[🔗 코드 위치](https://github.com/DonggunLim/Petple_front/tree/main/src/components/UI/Toast)

### ToastContainer 적용
최상위 `App` 컴포넌트에서 `ToastContainer`를 주입하여 `zustand`로 관리되는 `toast` 상태를 **전역에서 감지하고, 이를 렌더링**하는 방식으로 구현하였습니다.

```tsx
const App = () => {
  return (
    <QueryClientProvider client={queryClient}>
      ...
      <ToastContainer />
    </QueryClientProvider>
  );
};
```

### Toast Hook
toast 기능을 간편하게 호출할 수 있도록 커스텀 훅으로 만들었습니다.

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


***
공통 컴포넌트 설계 초기에 별도의 레포로 분리하여 관리하려 했지만, 일정상 여유가 없어 프로젝트 내에서 바로 사용하는 구조로 진행했습니다. 이로 인해 일부 컴포넌트는 Context API, 일부는 zustand를 사용하는 등 상태 관리 방식의 통일성을 갖지 못한 점은 아쉬움으로 남습니다. 또한 공통 컴포넌트를 일관된 패턴으로 설계하는 쉽지 않다는 점도 체감하게 되었습니다.

