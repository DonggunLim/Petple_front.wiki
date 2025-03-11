## [PresignedURL 적용]

Petple에서는 이미지를 AWS S3 버킷에 저장할 때 보안을 강화하기 위해 presigned URL 방식을 사용하고 있습니다. 

이 방식은 API 서버에서 60초간만 유효한 URL을 제공하고, 프론트엔드가 이 URL로 이미지를 직접 S3에 업로드한 뒤, 저장된 이미지의 URL을 다시 API 서버로 전송하는 구조입니다.

이 방식을 통해 API 서버는 이미지를 직접 처리하지 않아도 되어 성능과 보안 모두를 향상시킬 수 있었습니다.


presinedURL의 유효기간은 60초로 짧게 유지되게 설정해두었습니다.

### presignedURL을 생성하는 벡엔드 API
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


### 프론트엔드 이미지업로드 함수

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

## [추가 고려 해본것]

### 이미지 크기 리사이징
현재는 사용자가 업로드한 원본 이미지가 그대로 저장되기 때문에 로딩 속도와 저장 비용 측면에서 비효율적입니다. 따라서 이미지를 적절한 크기로 리사이징하여 저장하는 방법을 고민하게 되었습니다. 이를 조사하던 중 AWS의 Lambda 서비스를 이용한 이미지 리사이징 방법을 발견하여 적용하기로 했습니다.


Lambda 함수를 생성한 후, IAM 역할에 S3 접근 권한을 부여했습니다. 
그리고 S3에서 이미지가 업로드될 때 자동으로 Lambda 함수가 실행될 수 있도록 트리거를 설정했습니다. 
현재 이미지가 저장되는 경로가 images/ 폴더이기 때문에 prefix는 images/로 설정했습니다.


1. 정책 연결
![image](https://github.com/user-attachments/assets/ad3f6af2-2597-4868-98ef-e4e6e2291b66)


2. 트리거추가
![image](https://github.com/user-attachments/assets/11629687-7b42-4abe-8c7d-249033764c75)

3. lambda 함수코드, dependency 추가
![image](https://github.com/user-attachments/assets/210e3d3c-e6bb-4a6f-88bb-09d6fecaa12e)


## [겪었던 시행착오]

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
~~람다 함수에 연결할 layer를 만들때 호환되는 nodejs 런타임 버전과 아키텍처를 연결해 주고 재시도 해보니 해결되었습니다.~~ 

후에 sharp module에러로 인해서 layer 계층을 사용히지않고 직접 zip파일을 만들어 람다에 추가해주었습니다.


### Timeout error
함수의 제한시간을 소폭 조정 해주었습니다.
```
{
  "errorMessage": "2025-03-10T07:48:11.165Z 6866f540-e8cd-420e-a6b7-2b2a6f77c654 Task timed out after 3.06 seconds"
}
``` 

### not found sharp module

가장 시간을 많이 소비한 sharp module 이었습니다. 찾아보니 저랑 비슷한 상황인 사람들이 많았고 여러가지 방법으로 해결 했다는 글을 찾아 볼 수 있었습니다.


```"Something went wrong installing the \"sharp\" module"```

![image](https://github.com/user-attachments/assets/f3e69c6c-3877-4319-98c3-f785982210bb)

그 중에 저한테 효과가 있었던 방식은 sharp 버전을 다운그레이드 해주고 위 방식으로 해주니 해결이 되었습니다. 


### bucket upload Network error

Lambda 함수 코드와 dependency들은 현재 ZIP 파일로 압축한 뒤 S3 버킷에 저장하고, 이를 다시 Lambda에 등록해서 사용 중입니다. 이 과정에서 여러 번의 시행착오로 인해 S3 버킷에 ZIP 파일을 자주 업로드하게 되었는데, 때때로 원인을 알 수 없는 네트워크 오류가 발생했습니다. 처음에는 브라우저 문제라는 이야기를 듣고 브라우저를 바꾸는 등 다양한 시도를 해보았지만, 가장 효과적이었던 방법은 브라우저의 캐시를 주기적으로 삭제해주는 것이었습니다.

```
Unable to upload file to bucket due to network error
```
https://repost.aws/questions/QUoAy7SFkzTJKLx0dqkTdf_w/unable-to-upload-file-to-bucket-due-to-network-error


### 리사이징된 이미지가 왼쪽으로 로테이션 되어있는 현상
이미지 리사이징 과정에서 리사이징된 이미지가 갑자기 회전되는 현상이 있었습니다. 원인을 찾아보니 이미지의 EXIF 메타데이터 안에 있는 orientation이라는 정보 때문이었습니다. 이 orientation 메타데이터가 이미지의 회전 방향을 결정하는데, sharp 모듈에서 기본적으로 메타데이터를 유지하지 않기 때문에 이 현상이 발생한 것입니다.

이 문제를 해결하기 위해 sharp에서 EXIF 메타데이터를 유지하도록 .withMetadata() 메서드를 추가해주었습니다.
```
const resizedImage = await Sharp(originalImage.Body)
      .resize({ width: 300 })
      .toFormat("jpeg")
      .withMetadata()
      .toBuffer();
```


## [결과] 
리사이즈 전
![image](https://github.com/user-attachments/assets/b513dbc2-c0c8-4658-a92e-bed249bd0c07)
리사이즈 후
![리사이즈후](https://github.com/user-attachments/assets/4c6dc7de-0a33-4e38-9d83-cfa6f4635122)
 