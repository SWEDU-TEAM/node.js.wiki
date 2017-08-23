오픈소스 개발참여 실습

# 오소조

### node.js

nodej는 자바스크립트 엔진 ‘V8’ 위에서 동작하는 이벤트 처리 I/O 프레임워크다.

내장 HTTP 서버 라이브러리를 포함하고 있어서 웹 서버에서 아파치, 톰캣 등의 별도 소프트웨어 없이 동작하는 것이 가능합니다.

### 사용언어 
javascript

### 주요기능소개
nodejs는 javascript를 웹 브라우저에서 독립시킬 수 있기에 이를 활용하여 서버를 만들 수 있습니다.

### 내부사항

![c1](https://user-images.githubusercontent.com/23625092/29595862-febbe4dc-87f4-11e7-8a3f-35595b03b592.PNG)

![1](https://user-images.githubusercontent.com/23625092/29595881-1f3f89e8-87f5-11e7-8a8f-9a41bbbd8c2c.JPG)

![2](https://user-images.githubusercontent.com/23625092/29595882-1f6e7500-87f5-11e7-82b5-00c59ffb67ca.JPG)

## 서버를 만들자!!

호스트네임 & 포트를 설정하고
nodejs 의 내장모듈을 이용하여 서버를 구축할 수 있다.

```
 var http = require('http'); // node 내장 모듈 불러옴 
 var hostname = '127.0.0.1'; // localhost와 동일 
 var port = 3000; 
 http.createServer(function(req, res){
 res.writeHead(200, { 'Content-Type': 'text/plain' }); 
 res.end('Hello World\n'); })
 .listen(port, hostname); 
 console.log('Server running at http://'+hostname+':'+port);
```
