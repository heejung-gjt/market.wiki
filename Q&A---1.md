### Q View에서 데이터 가공 후 템플릿에 데이터 넘겨주는게 좋은가

이미지를 s3에 넣으면서 로직이 변경되어야 했다. 메인 화면에는 이미지가 한 장 필요하기 때문에 장고 템플릿을 아래의 로직과 같이 작성하면 한 장의 이미지를 가져 올 수 있었다
```html
{{article.photo.first.image}} 
```

이때 view에서 아래와 같이 로직을 작성하면 템플릿에서 그대로 가공된 데이터를 사용하면 된다. 
```python
        articles = [
        {   'pk': article.pk,
            'writer_image': article.writer.image,
            'writer': article.writer,
            'image': Photo.objects.filter(article__pk = article.pk).first().image,
            'nickname': article.writer.nickname,
            'title': article.name,
            'price': article.price,
            'price_rate': article.article_price.discount_rate,
            'comment': article.comment.all(),
            'like': len(article.like.users.all()),
            'address': article.address
        } for article in articles]
```

장고 템플릿으로 이미지를 불러오는게 덜 중복되는 것 같긴 하다. 위의 로직처럼 구현하게 되면 한장의 이미지가 필요한 경우 위의 모든 로직을 똑같이 작성해야 하기 때문에 중복의 양이 더 많아지는 것 같다.   