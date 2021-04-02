## Commit Rule
Add, Fix, Update, Delete 네가지 키워드를 기준으로 작성하되   
이외의 상황은 [링크](https://blog.ull.im/engineering/2019/03/10/logs-on-git.html)를 참고하여 작성한다.   
예시) Add login page, Fix list in Mypage

## PR Rule
#23 / <commit message>

## Lint
```js
    // 세미콜론 붙이기
    'semi': ['error', 'always'],
    // 작은 따옴표 사용
    'quotes': ['error', 'single'],
    // 조건/반복문/제어문에 중괄호 사용
    'curly': 'error',
    // 오브젝트에 속성으로 접근할 때는 .(점)을 사용한다.
    'dot-notation': ['error', { allowKeywords: true }],
    // disallow declaration of variables that are not used in the code
    'no-unused-vars': ['error', {
      'args': 'none'
    }],
    // , 뒤의 공백
    'comma-spacing': ['error', { before: false, after: true }],
    // :을 사용하는 경우 뒤에 공백
    'key-spacing': ['error', {
      'afterColon': true
    }],
    // 산술 연산자, 비교 연산자 앞뒤 공백
    'space-infix-ops': 'error',
    // 탭 사이즈
    'indent': ['error', 2],
    // console.log 경고
    'no-console': ['warn'],
```
그 외의 코드 작성 규칙
1. 결과값이 여러개인 것은 복수형으로 작성한다.
2. 함수와 함수 사이에는 줄바꿈이 있어야 한다.
3. 변수명은 CamelCase를 사용한다
4. this를 사용하지 않는한 화살표 함수를 사용한다.
5. 변수 선언은 const를 우선 선언한다.
6. import는 라이브러리를 우선 선언한다.

## Version
Node: 15.9.0   
npm: 7.5.3

## ETC

- 개인 컨디션 조절을 위해 단체 줌 회의는 새벽 2시까지로 제한한다
- 식사 시간은 오후 1시 ~ 오후 2시, 오후 7시 ~ 오후 9시로 정한다
- 1주일 중 하루는 개인이 작성한 코드 돌아보기