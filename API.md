### USER API
|기능|METHOD|URI|
|:---:|:---:|:---:|
|회원가입|POST|/api/signup|
|로그인|POST|/api/login|
|로그아웃|GET|/api/auth/logout|
|토큰 재발행|GET|/api/users/reload|

***

### POST API
|기능|METHOD|URI|
|:---:|:---:|:---:|
|게시글 전체 조회|GET|/api/posts|
|게시글 상세 조회|GET|/api/posts/{postId}|
|게시글 작성|POST|/api/posts|
|게시글 수정|PUT|/api/posts/{postId}|
|게시글 삭제|DELETE|/api/posts/{postId}|
|게시글 좋아요 토글|POST|/api/likes/{postId}|

