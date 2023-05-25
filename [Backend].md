# 1.1 One-To-Many associations
취미 공유 사이드 프로젝트인 **alike**의 기획을 간략하게 하고나서, 백엔드부터 손을 봐야겠다는 생각을 했다. 개인적으로 과거에, 처음으로 회사에 몸을 담기 위해 취업 준비를 했던 시절 NOSQL인 **Mongo DB**라는 것을 썼었다. 그런데 이번에는 SQL 데이터베이스를 한번 써보고 싶었다. 그래서 찾은 것이 **PostgreSQL**이다.

쉽지 않았다. 그리고 꽤 어려웠다. [Sequelize](https://sequelize.org/docs/v6/getting-started/)라는 라이브러리를 express, typescript와 함께 사용을 했다. 그리고 과거에 썼던 **mongoose**와 자연스레 비교가 되었고, 첫 느낌으로는 **mongoose**가 함수 지원을 잘 해준다는 느낌을 받았다. 나중에는 느낌이 바뀔 수도 있다.

<p align="center">
<img width="441" alt="스크린샷 2023-05-26 00 14 02" src="https://github.com/taesung1993/alike/assets/58736618/f6d6e8f6-cd65-4ff8-9703-f52abddbf6bd">
</p>

이유는 저 위의 그림녀석 때문이었다. 그림으로만 봐서는 1:1 관계 같지만, 사실 1:M 관계이다, 즉, 카테고리는 여러 개의 취미(Class)를 가질 수 있다는 것이다.

```typescript
// [1]
Category.hasMany(Class, {
  sourceKey: "id",
  foreignKey: "categoryId",
  as: "class",
});

// [2]
Class.belongsTo(Category, {
 foreignKey: "categoryId",
})
```

**구글링**, **ChatGPT**, **시퀄라이징 문서** 등 참조할 수 있는 것들을 총 동원을 했는데
`Class.belongsTo called with something that's not a subclass of Sequelize.Model` 이런 에러가 출력되었다.

솔직히 지금도 왜 잘 되는지는 모르겠지만, **[2]** 코드를 지워주니 알아서 외래키가 알아서 잘 적용이 되었고, **Class** 데이터를 **Postman**을 이용해서 만들어도, 알아서 카테고리 아이디를 받아 유무 유효성 검사도 해주었다.

# 1.2 Sequelize.literal
어째 관계까지는 잘 만들었다. 하지만, 클래스 상위 데이터인 **카테고리**를 서버에서 가져왔을 때, **classCount**라는 녀석을 보여주고 싶었다. 이녀석으로 말하자면, **Category**를 필두로한 **Class**의 개수를 뜻한다. 

<p align="center">
<img width="558" alt="스크린샷 2023-05-26 00 33 32" src="https://github.com/taesung1993/alike/assets/58736618/5a69f1ce-89f6-4aaf-a054-c9f3f336367c">
</p>

이렇게 구현해야하는 이유는 위 그림 때문이다. 허접하게 빠르게 구현한 카테고리 항목 옆에 **클래스 수**를 나타내주고 싶었기 때문이다. **mongoose**를 썼을 때는, **populated**라는 기능을 이용하여, 카테고리를 불러왔을 경우 하위 데이터를 내려줬던 것 같다. 뭐 일단, **Sequelize**도 비슷했다.

```typescript
const categories = await Category.findAll({
   include: {
     model: Class,
     as: "class"
   }
});
```

이 방법을 쓰니 잘 내려주긴 했는데, 문제는 카테고리 안에 있는 **클래스 배열**을 다보여주기 때문에 매우 지져분하다는 느낌이 들었다. 화면에서 원하는 것은 **클래스**의 개수이다. 데이터의 남용을 야기할 수 있다고 판단했다. 그래서 개수만 내려주고 싶었는데, 쉽지 않았다. 생각보다 자료가 많이 없더라...

그래서 반신반의로 **ChatGPT**를 이용해보았는데
```typescript
const categories = await Category.findAll({
   attributes: {
     include: [
       [
         sequelize.literal(
           '(SELECT COUNT(*) FROM "class" WHERE "class"."categoryId" = "Category"."id")::integer'
         ),
         "classCount",
       ],
     ],
   },
});
```
이런 녀석이 나왔다. **클래스**의 외래키인 **categoryId**와 이에 상응하는 **카테고리**의 **id**가 일치하는 클래스의 개수를 **number** 타입으로 반환해라
이런 뜻이다. 개인적으로 SQL문법을 잘 몰랐지만, **SELECT**가 어떤 녀석인지 찾아보고, **SELECT * from class ... WHERE**, **Join**까지 써보니 완벽히는 몰라도 어떤 느낌인지는 알겠더라... 이로써 첫 번째 목적은 달성했다. 차례대로 모델을 하나씩 만들며, **Swagger**도 구현해보고, **GCP**같은 서비스를 이용해보면서 **사진 업로드** 구현까지 해야된다는 것을 생각하면 갈길이 꽤 멀다.

지금은 무엇인지 정확히 모르는 것들이 많지만, 개인적인 경험으로는 쓰면서 느끼고 다시 찾으면서 깨달은 것들이 많기 때문에, 그런 시행착오를 겪다보면 내 지식으로 환원되지 않을까라는 생각을 해본다. 다음 개발일지에는 더 발전된 내용이 적어지기를 기원한다.