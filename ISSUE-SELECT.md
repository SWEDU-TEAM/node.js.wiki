### 이슈 선택
![issue1](https://user-images.githubusercontent.com/23625092/29646742-34e05946-88c0-11e7-9355-3691d03376ed.PNG)

### 설명

pause() 라는 함수가 입력 스트림에서 데이터 처리 부분 뿐만 아니라 종료 이벤트에서도 일시중지 될거라 예상했지만 그렇지 않았다.

![issue2](https://user-images.githubusercontent.com/23625092/29646744-34eae884-88c0-11e7-8454-4fefae9d7c25.PNG)

end와 같은 데이터가 전혀 없는 Zero-Length HTTP 에서 예상대로 작동하지 않아서 테스트 케이스를 또 추가해보았다.

![issue3](https://user-images.githubusercontent.com/23625092/29646743-34e316b8-88c0-11e7-8e16-4ce64698d998.PNG)


# Test

check _stream_readable.js
![](https://user-images.githubusercontent.com/19966980/29652955-d7c03858-88e2-11e7-8979-b050f6275c3a.png)

compare parameter
![](https://user-images.githubusercontent.com/19966980/29653096-66a1be7a-88e3-11e7-944b-07ac2c924af1.png)




https://github.com/nodejs/node/issues/14976