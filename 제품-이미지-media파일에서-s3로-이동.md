초반에 여러 이미지를 어떻게 [aws s3](https://heejung-gjt.github.io/aws1)에 업로드할지 방법이 떠오르지 않아 한 개의 이미지를 등록하는 프로필 이미지만 s3에 업로드 하였다. 시간이 지나면서 media에 이미지 파일이 쌓이게 되었고 글을 삭제/수정하면 DB에서는 이미지가 지워졌지만 media폴더에 파일 자체는 그대로 남아 있게 되어 공간을 낭비하는 기분이 들었다. 해결할 수 있는 방법은 여러개 있는 듯 하지만 s3가 미디어 파일의 스토리지 역할을 하기 때문에 s3에 제품 이미지를 업로드 시키는 로직 으로 변경하였다.

> 여러개의 이미지 s3에 넣기
```python
        s3_url = "https://django-s3-practices.s3.ap-northeast-2.amazonaws.com/"
        client = boto3.client(
            's3',
            aws_access_key_id=AWS_ACCESS_KEY_ID,
            aws_secret_access_key=AWS_SECRET_ACCESS_KEY,
        )
        bucket = AWS_STORAGE_BUCKET_NAME
        for file in dto.image:
            now = datetime.now().strftime('%Y%H%M%S')
            client.upload_fileobj(
                file,
                bucket,
                now+file.name,
                ExtraArgs={
                     "ContentType": file.content_type,
                }
            )
            Photo.objects.create(
            article = article,
            image = s3_url+now+file.name
            )  
```

<br>

> 제품 이미지 수정하기   
프로필 이미지는 하나이기 때문에 update를 하면 이미지가 자동으로 변경되지만(s3에 저장되어 있는 이전 프로필 이미지는 따로 삭제해야 함) 여러개의 제품을 update하기 위해서는 기존의 이미지를 모두 삭제 후 다시 create하는 방식으로 구현하였다
```python
        session = Session(
        aws_access_key_id=AWS_ACCESS_KEY_ID,
        aws_secret_access_key=AWS_SECRET_ACCESS_KEY,
        region_name=AWS_S3_REGION_NAME
        )
        s3 = session.resource('s3')
        s3_url = "https://django-s3-practices.s3.ap-northeast-2.amazonaws.com/"
        client = boto3.client(
            's3',
            aws_access_key_id=AWS_ACCESS_KEY_ID,
            aws_secret_access_key=AWS_SECRET_ACCESS_KEY,
            )
        bucket = AWS_STORAGE_BUCKET_NAME

        if dto.image:
            photos = Photo.objects.filter(article__pk = dto.article_pk)
            for photo in photos:
                photo = photo.image.split('/')[-1]
                client.delete_object(
                    Bucket= bucket,
                    Key = photo
                )
            Photo.objects.filter(article__pk = dto.article_pk).delete() 
            for file in dto.image:
                now = datetime.now().strftime('%Y%H%M%S')
                s3.Bucket(AWS_STORAGE_BUCKET_NAME).put_object(
                Key = now+file.name,
                Body = file
                )
                Photo.objects.filter(article__pk = dto.article_pk).create(
                    article = article,
                    image = s3_url+now+file.name
                ) 
```

<br>

- 여러개의 이미지를 수정하는 더 나은 방법 찾아보기
- 프로필 이미 수정시 이전 이미지는 s3에 남아있음 update하기 전에 delete_object로 이미지 지우기
 