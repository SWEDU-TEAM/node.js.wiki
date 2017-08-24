## 리눅스
![linux1](https://user-images.githubusercontent.com/23625092/29603371-edd64e6c-881e-11e7-819b-b2bf63ebe273.jpg)

## 실제 COMMIT 된 문서들을 참조
![s2](https://user-images.githubusercontent.com/23625092/29603466-346e234a-881f-11e7-8f8d-7d24b1e95aa1.PNG)

![s2-1](https://user-images.githubusercontent.com/23625092/29603372-ee064e5a-881e-11e7-94e4-3b32cf69bb34.PNG)

--gcc 4.9.4.이상

실제 official document에 있는 js파일을 test 대신에 넣어서 빌드한다.
![s2-3](https://user-images.githubusercontent.com/23625092/29603636-d238f38e-881f-11e7-9e72-638f43caab6e.PNG)

![s2-2](https://user-images.githubusercontent.com/23625092/29603373-ee0a29ee-881e-11e7-979d-2f422ca4ea4e.PNG)

### Hello World를 찍자!!
nodejs 파일 중에서 hello world.js 발견!!!

![hello](https://user-images.githubusercontent.com/23625092/29604599-ff314d8e-8822-11e7-8143-4e069bd280d2.PNG)
![hello2](https://user-images.githubusercontent.com/23625092/29604677-3ad0641a-8823-11e7-8bba-67bae25ed976.PNG)

### 개인 Server 를 만들어보자.

### 소스코드<br>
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
Ctrl+X 로 빠져나온뒤 server.js 로 저장한다.<br>
<br>
![a1](https://user-images.githubusercontent.com/23625092/29645579-6b6f310a-88b9-11e7-9ce3-05d4642481bf.PNG)<br>

## 실행화면<br>
![a3](https://user-images.githubusercontent.com/23625092/29645580-6b7b7c26-88b9-11e7-8fbf-e9a3a5c86016.PNG)<br>

