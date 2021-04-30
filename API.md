# [API]

## GET /main 
:로그인 후 첫 화면(오늘의 이슈) 관련 정보를 가져옵니다. 로그인 되어있고 이미 투표를 했다면 현재 득표 현황과 댓글들도 가져옵니다.
optional : path parameter로 날짜를 주면 그 날짜의 오늘의 이슈를 가져옵니다. (ex: GET /main/2020-02-02)

* 로그인 여부는 헤더의 토큰으로 확인합니다.
* 투표 여부는 서버에서 확인합니다.

output
```
{
  "postId" : 1
  "title" : "Cat is better than Dog",
  "voted" : true
  "agree" : 5,
  "disagree" : 5,
  "comments" :[{
    "commentId" : 3,
    "text" : "Cat is better",
    "like" : 3,
    "createdAt":"2020-02-02",
    "agree" : true
  },
  {
    "commentId" : 4,
    "text" : "Dog is better",
    "like" : 3,
    "createdAt":"2020-02-02",
    "agree" : false
  }]
}
```

## POST /main/vote 
: 이슈에 대한 찬성/반대를 입력합니다.
* 헤더에 로그인 때 인증받은 토큰이 있어야 합니다.

input
```
{
  "postId" : 1,
  "vote" : true
}
```

output
```
{
  "voted" : true,
  "agree" : 5,
  "disagree" : 5,
  "comments" :[{
    "commentId" : 3,
    "text" : "Cat is better",
    "like" : 3,
    "createdAt":"2020-02-02",
    "agree" : true
  },
  {
    "commentId" : 4,
    "text" : "Dog is better",
    "like" : 3,
    "createdAt":"2020-02-02",
    "agree" : false
  }]
}
```

## POST /main/comment 
: 이슈에 대한 댓글을 입력합니다.
* 헤더에 로그인 때 인증받은 토큰이 있어야 합니다.

input
```
{
  "postId" : 1,
  "text" : "Dog is better"
}
```

output
```
{
  "voted" : true,
  "agree" : 5,
  "disagree" : 5,
  "comments" :[{
    "commentId" : 3,
    "text" : "Cat is better",
    "like" : 3,
    "createdAt":"2020-02-02",
    "agree" : true
  },
  {
    "commentId" : 4,
    "text" : "Dog is better",
    "like" : 3,
    "createdAt":"2020-02-02",
    "agree" : false
  }]
}
```

## GET /main/like 
: 내가 쓴 댓글에서 받은 좋아요의 총합을 보여줍니다.
*헤더에 로그인 때 인증받은 토큰이 있어야 합니다.

output
```
{
  "like" : 3
}
```
## POST /main/like 
: 댓글에 좋아요를 등록합니다.
* 헤더에 로그인 때 인증받은 토큰이 있어야 합니다.

input
```
{
  "commentId":3,
  "postId":1
}
```

output
```
{
  "voted" : true,
  "agree" : 5,
  "disagree" : 5,
  "comments" :[{
    "commentId" : 3,
    "text" : "Cat is better",
    "like" : 3,
    "createdAt":"2020-02-02",
    "agree" : true
  },
  {
    "commentId" : 4,
    "text" : "Dog is better",
    "like" : 3,
    "createdAt":"2020-02-02",
    "agree" : false
  }]
}```
## GET /main/small 
: 오늘 등록된 무작위 사소한 이슈 관련 정보를 가져옵니다. 로그인 되어있고 이미 투표를 했다면 현재 득표 현황과 댓글들도 가져옵니다.
optional : path parameter로 postId를 주면 해당 사소한 이슈를 가져옵니다. (ex: GET /main/small/3)
   query로 date를 주면 그날 등록된 무작위 사소한 이슈 관련 정보를 가져올 수 있습니다. (ex: GET/main/small?date=2021-03-24)
* 로그인 여부는 헤더의 토큰으로 확인합니다.
* 투표 여부는 서버에서 확인합니다.

output
```
{
  "postId" : 5
  "title" : "small Cat is better than Dog",
  "voted" :  1, // 0: 투표안함, 1: 반대, 2: 찬성
  "agree" : 5,
  "disagree" : 5,
  "comments" :[{
    "commentId" : 6,
    "text" : "small Cat is better",
    "like" : 3,
    "createdAt":"2020-02-02",
    "agree" : true
  },
  {
    "commentId" : 7,
    "text" : "small Dog is better",
    "like" : 3,
    "createdAt":"2020-02-02",
    "agree" : false
  }]
}
```

## POST /main/small 
: 새 사소한 이슈를 등록합니다.
* 헤더에 로그인 때 인증받은 토큰이 있어야 합니다.

input
```
{
  "title":"small Cat is better than Dog"
}
```

output
```
{
  "postId" : 5
  "title" : "small Cat is better than Dog",
  "voted" :  1, // 0: 투표안함, 1: 반대, 2: 찬성
  "agree" : 5,
  "disagree" : 5,
  "comments" :[{
    "commentId" : 6,
    "text" : "small Cat is better",
    "like" : 3,
    "createdAt":"2020-02-02",
    "agree" : true
  },
  {
    "commentId" : 7,
    "text" : "small Dog is better",
    "like" : 3,
    "createdAt":"2020-02-02",
    "agree" : false
  }]
}```
## GET /main/hotissue 
: 사소한 이슈 중 투표수 많은 것 3개까지 가져오기. 3개 미만이면 있는것만

output
```
{
  "hotIssues":[{
    "postId":2,
    "title":"small issue 2"
  },{
    "postId":3,
    "title":"small issue 3"
  }]
}
``` 
## POST /report/issue 
: 사소한이슈를 신고합니다.
* 헤더에 로그인 때 인증받은 토큰이 있어야 합니다.

input
```
{
  "postId":"3",
  "title":"small issue 3"
}
```
output
```
"success!"
```
## POST /report/comment 
: 댓글을 신고합니다.
* 헤더에 로그인 때 인증받은 토큰이 있어야 합니다.

input
```
{
  "postId":"6",
  "text":"small Cat is better"
}
```
output
```
"success!"
```

## POST /signup  💚
: 회원가입

input
```
{
  "username": "nam",
  "nickname": "test",
  "password": "123456789",
  "email": "qwer@gmail.com"
}
```
output
```
{
  "id": 7,
  "username": "nam",
  "nickname": "test",
  "email": "qwer@gmail.com",
  "image": "기본이미지 url",
  "updatedAt": "2021-03-17T06:45:35.305Z",
  "createdAt": "2021-03-17T06:45:35.305Z"
}
// 실패시
{ message: '이미 가입한 회원입니다.' }
```

## POST /login 💚
: 로그인

input
```
{
  "username": "nam",
  "password": "123456789",
}
```
output
```
{
  "accToken": "adfkadjfladfjia.adkflajfkjasjf.adlkfjalsfjjas"
}
```
**단! 이 때 cookie로 rfToken도 함께 전달됩니다.**
(accToken 유효시간: 30분, rfToken 유효시간: 1시간)

## GET /rfTokenRequest 💚
: accToken이 만료됐을 때 rfToken을 이용해서 accToken을 다시 받아오는 endpoint입니다.

_**! req.cookies.rfToken을 함께 input 해줘야 합니다 !**_

input
```
none
```
output
```
{
  "accToken": "adfkadjfladfjia.adkflajfkjasjf.adlkfjalsfjjas"
}
```
**단! 이 때 cookie로 rfToken도 함께 전달됩니다.**
(accToken 유효시간: 30분, rfToken 유효시간: 1시간)

## GET /mypage 💚
: 마이페이지에서 필요한 정보를 가져올 수 있는 endpoint입니다.

_**! req.headers.authorization 을 함께 input 해줘야 합니다 !**_

input
```
none
```
output
```
{
  "userData": {
    "id": 7,
    "username": "test3",
    "nickname": "test3",
    "email": "rtyu@gmail.com",
    "image": "기본이미지 url",
    "updatedAt": "2021-03-17T06:45:35.305Z",
    "createdAt": "2021-03-17T06:45:35.305Z" 
  },
  "like": 127
}
```

## POST /mypage/changePwRequest 💚
: 현재 비밀번호와 새로운 비밀번호를 보내면, 서버에서 해당 유저의 비밀번호를 업데이트 해줍니다.

_**! req.headers.authorization 을 함께 input 해줘야 합니다 !**_

input
```
{
  "password": "123456789",
  "fixPassword": "987654321"
}
```
output
```
{
  "message": "비밀번호 수정이 완료되었습니다."
}
```

## POST /callbackGit 🧡
: OAuth 관련입니다! (GIT) authorizationCode를 body에 담아 보내면, server가 git에서 access-token을 받아와 json으로 보내줍니다.

input
```
{
  "authorizationCode": "example_auth_code"
}
```
output
```
{
  "accToken": "adfsfasf.dasfdfegio.dfioahf"
}
```

## POST /callback 💚
: OAuth 관련입니다! (GOOGLE) 처음 소셜 로그인 할 때 사용하는 endpoint로써, client에서 auth code를 발급 받을 수 있는 google apis url에 접근합니다. 그러면 

authorizationCode를 body에 담아 보낼 필요없이 자동으로 서버에서 모든걸 해결한 뒤 클라이언트에게 accToken만을 보내줍니다.

**단! 이때 auth code를 발급 받는 url은 제가 알고 있습니다. 해당 부분 진행하실 때 저에게 알려주세요!**

input
```
none
```
output
```
{
  "accToken": "example.dafdsfgfb.sdgrh4",
  "userData": {
    "id":8,"username":"9025823502374",
    "nickname":"남형진",
    "hashedpw":"socialLogin",
    "email":"psky1143@gmail.com",
    "image":"https://lh6.googleusercontent.com/-M-2oK2-Wd3k/AAAAAAAAAAI/AAAAAAAAAAA/AMZuucmok7lLLx1v3o32yj1IVPlxpfaMQw/s96-c/photo.jpg",
    "updatedAt":"2021-03-22T00:10:44.426Z","createdAt":"2021-03-22T00:10:44.426Z"
  }
}
단! 이때 cookie로 rfToken도 같이 받습니다.
```


## POST /callbackRf 🧡
: OAuth 관련입니다! (GOOGLE) 두번째 이상 구글 로그인할 때 사용하는 endpoint입니다. client에서 refresh_token을 가지고 server의 해당 endpoint에 접근하면, accToken을 다시 발급해줍니다.

input
```
none
```
output
```
{
  accToken:  
  {
    access_token: 'example.afsdgfkwopknln/cmnjdsbnjf,c.czxcqwd',
    expires_in: 3599,
    scope: 'https://www.googleapis.com/auth/analytics.readonly',
    token_type: 'Bearer'
  }
}

단! 이때 cookie로 rfToken도 같이 받습니다.
```

## POST /changeNickname 🧡
:
accToken 필요
input
```
{
  nicknameFix: '바꿀 닉입니다',
  password: '12345' 
}
```
output
```
none
```


