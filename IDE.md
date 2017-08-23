### 웹스톰(Web-Storm)![stage2-6](https://user-images.githubusercontent.com/23625092/29599967-fa379e88-880d-11e7-9a5b-3ace27d2145d.PNG)
-HTML, CSS, JavaScript등 Client Side 개발을 주로 할 수 있는 통합개발환경(IDE)
-Node.js와 같은 JavaScript를 통한 서버 구현 기술이 나오면서 WebStorm을 통해 Server Side개발도 가능
### IDE 프로젝트 개발환경
![statge2](https://user-images.githubusercontent.com/23625092/29600253-cf42b940-880f-11e7-8b21-071ee8ce48aa.png)

## Hello World를 찍는 서버를 구축해보자!!!
```
var http = require('http'); // node 내장 모듈 불러옴
var hostname = '127.0.0.1'; // localhost와 동일
var port = 3000;

http.createServer(function(req, res){
    res.writeHead(200, { 'Content-Type': 'text/plain' });
    res.end('Hello World\n');
}).listen(port, hostname);

console.log('Server running at http://'+hostname+':'+port);
```

## 실행(웹스톰)
![stage2-3](https://user-images.githubusercontent.com/23625092/29600338-3145db4a-8810-11e7-8342-95d62cb613c4.PNG)
## 실행(cmd창)
![stage2-4](https://user-images.githubusercontent.com/23625092/29600332-28394f3c-8810-11e7-939f-80c90fe201ae.PNG)
## 실행화면 ( 웹브라우저 )
![stage2-5](https://user-images.githubusercontent.com/23625092/29600330-23b1e960-8810-11e7-982d-3a9510892419.PNG)


