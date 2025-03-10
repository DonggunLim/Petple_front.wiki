현재 petple에서는 이미지를 aws s3 버킷에 저장중입니다.
보안을 위해서 presignedUrl 방식으로 api서버에서 url을 제공하고 프론트엔드는 이미지를 저장하고 저장된 이미지 url을 api서버로 다른 데이터와 함께 보내주고 있습니다.

<br>

presinedURL의 유효기간은 60초로 짧게 유지되게 설정해두었습니다.

### 백엔드 presignedURL 요청 api
```javascript
const getPresignedUrl = async (req, res, next) => {
  const { fileName, fileType } = req.query;
  if (!fileName || !fileType) {
    throw createError(400, '파일이름과 타입이 필요합니다.');
  }
  const params = {
    Bucket: config.aws.s3.bucketName,
    Key: `images/${fileName}`,
    ContentType: fileType,
  };
  try {
    const command = new PutObjectCommand(params);
    const presignedUrl = await getSignedUrl(awsS3, command, { expiresIn: 60 });
    return res.status(200).json({ success: true, presignedUrl });
  } catch (error) {
    next(error);
  }
};
```


### 이미지업로드 함수
```typescript
// imageUpload.ts
export const imageUpload = async (file: File) => {
  try {
    const presignedUrl = await getPresignedUrl({
      fileName: `${file.name}-${Date.now()}`,
      fileType: file.type,
    });
    const response = await axios.put(presignedUrl, file, {
      headers: { "Content-Type": file.type },
    });
    if (response.status === 200) {
      return presignedUrl.split("?")[0];
    }
  } catch (error) {
    throw error;
  }
};

export const multipleImageUpload = async (files: File[]) => {
  try {
    const promises = files.map((file) => imageUpload(file));
    const response = await Promise.all(promises);
    return response;
  } catch (error) {
    throw error;
  }
};

```

### [추가 고려 해본것]

### 이미지 크기 리사이징
현재 이미지는 유저가 전달한 크기 그대로 s3에 저장을 하는 방식입니다. 그래서 이미지 리사이징을 통해서 크기를 줄여 최적화해주는 방법을 고려하였습니다.
이때 조사를 해본결과 AWS의 lambda서비스를 통해서 이미지 리사이징 방식을 발견하였고 적용해보려고 했습니다.

lambda함수를 만들고 lambda에서 사용하는 역할에 s3에 접근할수있는 정책을 연결 해주었습니다.
![image](https://github.com/user-attachments/assets/ad3f6af2-2597-4868-98ef-e4e6e2291b66)


s3 이미지가 업로드 되었을때 함수가 트리거가 될수 있게 트리거를 추가해주었습니다.
그리고 현재 images/ 폴더 내부에 이미지가 저장되고 있기 때문에 prefix로는 images/를 설정해주었습니다.
![image](https://github.com/user-attachments/assets/11629687-7b42-4abe-8c7d-249033764c75)

layer라는 계층에 함수에서사용할 패키지들을 추가해주었고 함수 코드는 aws의 예시코드를 사용하였습니다.
![image](https://github.com/user-attachments/assets/6bcd7644-d1f8-45b0-8b98-ff164667280c)

테스트 코드를 돌려 보니 모듈을 인식하지 못하고있었습니다.
```
Response:
{
  "errorType": "Runtime.ImportModuleError",
  "errorMessage": "Error: Cannot find module 'aws-sdk'\nRequire stack:\n- /var/task/index.cjs\n- /var/runtime/index.mjs",
  "trace": [
    "Runtime.ImportModuleError: Error: Cannot find module 'aws-sdk'",
    "Require stack:",
    "- /var/task/index.cjs",
    "- /var/runtime/index.mjs",
    "    at _loadUserApp (file:///var/runtime/index.mjs:1087:17)",
    "    at async UserFunction.js.module.exports.load (file:///var/runtime/index.mjs:1119:21)",
    "    at async start (file:///var/runtime/index.mjs:1282:23)",
    "    at async file:///var/runtime/index.mjs:1288:1"
  ]
}
```
람다 함수에 연결할 layer를 만들때 호환되는 nodejs 런타임 버전과 아키텍처를 연결해 주고 재시도 해보니 해결되었습니다.


### 그 외 만났던 에러들
{
  "errorMessage": "2025-03-10T07:48:11.165Z 6866f540-e8cd-420e-a6b7-2b2a6f77c654 Task timed out after 3.06 seconds"
}  
