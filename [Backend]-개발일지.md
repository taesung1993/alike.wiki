# 1. One-To-Many associations
취미 공유 사이드 프로젝트인 **alike**의 기획을 간략하게 하고나서, 백엔드부터 손을 봐야겠다는 생각을 했다. 과거에, 처음으로 취업 준비를 했던 시절 NOSQL인 **Mongo DB**를 써봤기에, 이번에는 SQL 데이터베이스인 **PostgreSQL**를 써보고 싶었다.

쉽지 않았다. [Sequelize](https://sequelize.org/docs/v6/getting-started/)라는 라이브러리를 express, typescript와 함께 사용을 했다. 자연스레 **mongoose**와 비교가 되더라... 그리고 써본지 얼마 안된 감성평을 말하자면, 명령어를 안써도 된다는 점에서 **mongoose**의 사용성이 더 편하다는 느낌을 받았다

<p align="center">
<img width="441" alt="스크린샷 2023-05-26 00 14 02" src="https://github.com/taesung1993/alike/assets/58736618/f6d6e8f6-cd65-4ff8-9703-f52abddbf6bd">
</p>

이유는 저 위의 그림녀석 때문이었다. 1:1 관계 같지만, 사실 1:M 관계이다(카테고리는 여러 개의 취미(Class)를 가져야 하기 때문에).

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

솔직히 지금도 왜 잘 되는지는 모르겠지만, **[2]** 코드를 지워주니 알아서 외래키가 알아서 잘 적용이 되었고, **Postman**로  **Class** 데이터가 잘만들어졌다. 알아서 카테고리 아이디로 유효성 검사를 해주니 의도대로 잘 된다는 느낌을 받았다.

# 2. Sequelize.literal
어째 관계까지는 만들었다. 하지만, 클래스 상위 데이터인 **카테고리**를 서버에서 가져왔을 때, **classCount**라는 녀석을 보여주고 싶었다. 이녀석으로 말하자면, **Category**를 필두로한 **Class**의 개수를 뜻한다. 

<p align="center">
<img width="558" alt="스크린샷 2023-05-26 00 33 32" src="https://github.com/taesung1993/alike/assets/58736618/5a69f1ce-89f6-4aaf-a054-c9f3f336367c">
</p>

이렇게 구현해야하는 이유는 위 그림 때문이다. 허접스럽게, 빠르게 직접 만든 피그마 디자인을 보면, 카테고리 항목 옆에 **클래스 수**가 적혀져 있는데 위 디자인을 구현해야 했다. **mongoose**를 썼을 때는, **populated**라는 기능을 이용하여, 카테고리를 불러왔을 경우 하위 데이터를 보여줬었다. **Sequelize** 역시 비슷한 기능이 있었다.

```typescript
const categories = await Category.findAll({
   include: {
     model: Class,
     as: "class"
   }
});
```

처음 의도했던 것과 맞아 떨어졌는데, 문제는 카테고리 안에 있는 **클래스 배열**을 다 보여줘서 지져분하다는 느낌이 들었다. 화면에서 원하는 것은 **클래스**의 개수이다. 데이터의 시각적 남용을 야기한다는 생각이 들었다. 그래서 클래스의 개수만 내려주고 싶었는데, 쉽지 않았다. 생각보다 자료가 많이 없더라...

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
이런 뜻이다. 개인적으로 SQL문법을 잘 몰랐지만, **SELECT**가 어떤 녀석인지 찾아보고, **SELECT * from class ... WHERE**, **Join**까지 써보니 완벽히는 몰라도 어떤 느낌인지는 알겠더라...

지금은 무엇인지 정확히 모르는 것들이 많지만, 개인적인 경험으로는 쓰면서 느끼고 다시 찾으면서 깨달은 것들이 많기 때문에, 그런 시행착오를 겪다보면 내 지식으로 환원되지 않을까라는 생각을 해본다. 다음 개발일지에는 더 발전된 내용이 적어지기를 소망한다.
[시퀄라이징 서브 쿼리 참고자료](https://sequelize.org/docs/v6/other-topics/sub-queries/).

# 3. 절대경로 설정
틈틈히 백엔드 코드를 먼저 짜고 있었다. 그런데, **상대경로** 때문에 코드가 많이 더러워보였다.

```typescript
import { Media, MediaModel } from "../models/media"; // (1)
import { Media, MediaModel } from "@models/media"; // (2)
```
물론, 훌륭한 Vscode가 경로를 알아서 잡아주기 때문에 크게 문제될 것은 없지만, 묘하게 점 두개와 슬래시의 조합이 신경쓰이는 것은 어쩔 수 없나보다.
절대 경로를 설정하는 것은 생각보다 어렵지 않았다. tsconfig.json의 path 속성에 다음과 같이 기입해주면 된다.

```json
{
   "paths": {
      "@classes/*": ["src/classes/*"],
      "@config/*": ["src/config/*"],
      "@middlewares/*": ["src/middlewares/*"],
      "@models/*": ["src/models/*"],
      "@routers/*": ["src/routers/*"],
      "@services/*": ["src/services/*"]
   }
}
```

그리고 **ts-node**를 사용하기 때문에 **tsconfig-paths**라는 녀석은 **devDependency**로 설치해야한다.
설치 후, 명령어를 다음과 같이 바꾸기만 하면 된다.
```json
{
  "scripts": {
    "dev": "tsc-watch --onSuccess \"ts-node -r tsconfig-paths/register src/init.ts\""
  }
}
```

# 4. Auth Middleware
api를 **private**하게 만들어야할 때가 왔다. 프론트엔드 개발자로 재직하면서, **private한 api**를 사용하기 위해서는 헤더에 다음과 같은 정보를 넣었다.  

1. headers.authorization: Bearer 토큰 정보를 추가했다.
2. headers.x-api-key: Backend에서 설정한 x-api-key를 추가했다.

2번 방법까지는 이용할 필요성을 느끼지 못하여, 1번 방법만을 사용한 **미들웨어**를 만들어보고 적용하려 한다. 

**프로세스**는 다음과 같다.

1. 클라이언트가 로그인 및 회원가입 호출을 통해 받은 jwt 토큰을 헤더에 담아 요청한다.
2. 미들웨어에서 jwt 토큰의 유효성과 유저 id의 유효성을 검사한다.

미들웨어는 다음과 같이 사용할 수 있다.
```typescript
router.use(authMiddleware); // (1)
router.delete("/:id", authMiddleware, () => {}) // (2)
```

미들웨어 코드는 다음과 같다.
```typescript
import CustomError from "@classes/custom-error.class";
import { User } from "@models/user";
import jwtService from "@services/jwt.service";
import { NextFunction, Request, Response } from "express";
import { JsonWebTokenError } from "jsonwebtoken";
import { BaseError } from "sequelize";

export const authMiddleware = async (
  req: Request,
  res: Response,
  next: NextFunction
) => {
  try {
    const userIdFromToken = jwtService.getUserIdFromRequest(req); // (1)
    const account = await User.findByPk(userIdFromToken); // (2)
    const { password: _, ...user } = account!.dataValues;

    res.locals.user = user; // (3)

    next();
  } catch (error) {
    if (error instanceof CustomError) {
      return res.status(error.status).json({ error: error.message });
    }

    if (error instanceof JsonWebTokenError) {
      return res.status(401).json({ error: error.message });
    }

    if (error instanceof BaseError) {
      return res.status(401).json({ error: error.message });
    }

    res.status(401).json({ error: "유효한 자격 증명이 없습니다." });
  }
};
```

1. jwtService를 따로 만들어 토큰에서 userId를 추출한다.
2. 추출한 userId로 유저 정보를 찾는다.
3. 필요한 곳에서 사용할 수 있게 유저 정보를 res.locals에 담는다. 

개인적으로 3의 과정에서 유저 정보가 직접적으로 노출되지 않을까 염려되어 검색을 해보았다. 그런데 [스택오버플로우](https://stackoverflow.com/questions/62435943/does-user-website-has-access-to-express-res-locals-variables)에서 서버가 res.render함수를 사용하는 것과 같이 views에 데이터를 직접 제공하지 않는 이상 클라이언트에서 [res.locals](https://expressjs.com/ru/api.html#res.locals)에 접근할 수 없다는 의견이 나왔다. 이를 참고하여, 비밀번호를 제외한 모든 정보를 res.locals에 담아 유저 정보를 넘기는 것으로 미들웨어 작업을 마무리하였다.

# 5. MVC 패턴
**MVC** (모델-뷰-컨트롤러)는 디자인 패턴으로 사용자 인터페이스, 데이터 및 논리 제어를 구현하는데 널리 사용 된다. 작업하면서 리팩토링과 컨트롤러 함수의 필요성을 느꼈다. 따라서 이와 관련된 예제 코드를 찾아보던 중 **MVC 패턴**이라는 것을 알게되었다.
```typescript
// 1. Before
router.get("/", async (_: Request, res: Response) => {
  try {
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

    res.json(categories);
  } catch (error) {
    console.error("Error creating user:", error);
    res.status(500).json({ error: "Internal server error" });
  }
});

// 2. After
router.post("/", createCategory);
``` 

나는 프론트엔드 개발자로써 일할 때 항상 **One has one thing**을 염두하여 코드를 작성하려고 노력한다. 이러한 **관심사 분리**는 싫어하는 사람도 있지만, 협업 할때 관리와 업무포인트를 분산하여 향상시킬 수 있을 뿐더러, 코드의 수명이 짧은 프론트엔드의 변동성이라는 위험을 줄여줄 수 있다는 장점이 있다. 하지만 그렇게 하기 위해서는 정교한 디자인이 필요하다고 느낀다.
연습삼아 백엔드 코드를 작성 중이지만, 아직까지는 어떤 것에 관심을 두는지는 확실히 모르겠지만, 코드를 분산함으로써 가독성이 향상된 것 같긴하다.

- 모델: 데이터와 비지니스 로직을 관리
- 뷰: 레이아웃과 화면을 처리
- 컨트롤러: 명령을 모델과 뷰 부분으로 라우팅

# 6. Express-validator
API를 작성하다보니 **파라미터(body)**나 **쿼리(query)**의 유효성 검사의 필요성을 느꼈다. 유효성 검사는 프론트에서도 작업을 했었고, 백엔드 개발자분이 작업한 코드에서도 필드에 대한 유효성 검사 로직이 있었다. 

- age 필드는 Numeric한가?
- email 필드는 empty인가?
- email 필드는 이메일 형식이 지켜졌는가? 

위 프로세스를 추가함으로써, 데이터베이스에 잘못된 데이터가 적재되는 것을 1차적으로 막을 수 있다. 따라서 유효성 검사가 필요하다. 그래서 express-validator라는 라이브러리를 설치했다. 이 라이브러리를 이용하면, 유효성 검사 로직을 미들웨어단에서 추가할 수 있다.

```typescript
const VALIDATORS = {
  CREATE_CATEGORY: [
    body("name")
      .trim()
      .notEmpty()
      .withMessage("'name'(body) is empty or missing"),
  ]
}

router.post(ROUTES.CREATE_CLASS, VALIDATORS.CREATE_CLASS, createClass);
```

**req.body** 안에 name 필드가 공백인지를 검사하여, 이에 맞지 않는 경우 withMessage안에 있는 파라미터로 에러 메세지를 출력할 수 있다. 내가 만든 CustomError 클래스를 이용하여 다음과 같이 예외처리를 하였다.

```typescript
try {
    const result = validationResult(req);

    if (!result.isEmpty()) {
      throw new CustomError({
        status: RESPONSE_CODE.BAD_REQUEST,
        message: result.array()[0].msg,
      });
    }
} catch (error) {
    if (error instanceof CustomError) {
      return res
        .status(error.status)
        .json({ error: error.message });
    }
}
```

# 7. OnDelete: CASCADE
헤더의 인가(Authorization)값에 토큰을 넣어서 클래스를 생성을 요청하게 되면, creator에 jwt 토큰 인증을 거친 유저 정보가 저장된다. 유저와 클래스는 1:M 관계가 형성되었기 때문에, 유저는 자신이 생성한 클래스 정보를 불러올 수 있다. 그런데, 만약 유저가 탈퇴 했을 경우, 과거에 생성했던 클래스의 creator는 null값이 된 채로 남아있는 골치아픈 상태가 생겨버렸다. 

그래서 상황을 해결하고자, Sequelize 문서를 지하철 이동 중에 읽어 보았다. 그리고 onDelete라는 메서드를 발견하였다. 위 메서드에 **CASCADE**값을 대입하면, 유저가 탈퇴하게 되면, 자연스레 과거 유저가 생성했던 클래스 역시 같이 삭제된다라는 것을 알게되어 다음과 같이 적용하였다.
 
```typescript
User.hasMany(Class, {
  foreignKey: "creator",
  as: "createdClasses",
  constraints: false,
  onDelete: "CASCADE",
});
Class.belongsTo(User, {
  foreignKey: "creator",
  constraints: false,
  onDelete: "CASCADE",
});
```

# 8. Redis
**Key, Value** 형태의 구조를 가지고 있는 인메모리 데이터 구조 저장소라고 한다. 요 녀석을 사용하게 된 이유는 **이메일 인증** 때문이다. 인증 이메일을 보내게 되면, 핸들바에 생성한 6자리 난수를 보여줘야 한다. 그 후, 난수를 body 파라미터에 태워 인증을 받아야 하는데... 난수를 잠시동안 어딘가에 저장을 하긴 해야 하는데... 이 고민을 해결하기 위해 찾은 녀석이 바로 **Redis**였다.

데이터베이스에 저장하기엔 너무 가벼운 로직이다. 쿠키에 담기에는 안전하지 않다. 그래서 휘발성 메모리를 가지고 있고, Key-Value 형태로 간단하게 데이터를 가볍게 저장할 수 있을 뿐더러 만료시간까지 설정할 수 있으니 더할나위 없었다. 어떤 원리인지는 아직 모르겠으나, 메모리에서 데이터를 처리하기 때문에 속도가 매우 빠르다고 한다. 그리고 무료 버전의 경우 30Mb가 최대 용량이라 캐시 서버로 많이 쓴다고 한다.

```typescript
export const redis = createClient({
  url: `redis://${process.env.REDIS_USERNAME}:${process.env.REDIS_PASSWORD}@${process.env.REDIS_HOST}:${process.env.REDIS_PORT}`,
});

redis.on("error", (error) => console.log("Redis Client Error", error));

await redis.setEx(email, LIMIT_TIME, verificationNumber); // (1)
const value = await redis.get(email); // (2)
```

사용 방법도 매우 쉽다. **setEx**를 이용하여 만료시간을 지정하여 데이터를 저장할 수 있고, **get** 메서드를 이용하여 데이터를 꺼낼 수 있다. 굉장한 녀석이다 정말.

