### Q View에서 데이터 가공 후 템플릿에 데이터 넘겨주는게 좋은가

이미지를 s3에 넣으면서 로직이 변경되어야 했다. media폴더를 사용했을때는 model의 field가 imageField였기 때문에 템플릿에서는 articles를 for문 돌리는 안에 또다시 템플릿을 사용하여 제품의 이미지를 가져왔다. 
```python
<div class="product-imgs">
            {% for photo in article.photo.all %}
            <img class="product-img" src="{{photo.image.url}}" alt="">
            {% endfor %}
          </div>
```