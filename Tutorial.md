# pldr.js에서 실행되는 스크립트를 작성해보자!
## 준비물
1. 약간의 이해능력  
2. 컴퓨터  
3. 텍스트 편집기 (Notepad++로 진행할 것이나, 다른 에디터 사용해도 무방합니다.)  
4. Nukkit과 pldr.js

## 1. 개발의 기반을 잡아보자.
우선은 nukkit 폴더 내에 scripts 폴더에 들어가보자.  
없다면 nukkit 내의 plugins 폴더에 pldrjs의 jar파일이 있는지 확인하고 너킷을 켰다가 꺼보자. 생길 것이다.  
![script 폴더](http://i.imgur.com/DErr7m7.png)

## 2. HelloWorld를 작성해보자.
notepad++에서 새 파일을 누른 후에, 아래와 같이 적는다.
```js
$$.print("안녕하세요!");
```
![Hello, World!](http://i.imgur.com/763R1GG.png)
위의 뜻은 나중에 설명할 것이다.  
다 되었다면, 한글을 사용했기 때문에 인코딩을 UTF-8 로 바꿔줘야 한다. 별로 어려울 것 없다.  
위의 인코딩을 누르고 `UTF-8 (BOM 없음)으로 변환` 버튼을 눌러주면 된다.  
![UTF-8 변환](http://i.imgur.com/VFMp7MF.png)

이후 nukkit 폴더 내의 scripts 폴더에 아무런 이름으로나 저장한다. (단, .js로 끝나야 한다.)  
나는 helloworld.js로 했다.  
![helloworld.js](http://i.imgur.com/fFvPYVh.png)  

이후 너킷을 실행시켜보면, 정상적으로 `안녕하세요!`가 뜨는 것을 알 수 있다.  
![Nukkit Hello world](http://i.imgur.com/z8bHv2j.png)

자, 이쯤 되면 저 `$$.print("안녕하세요!");`의 뜻을 아는 사람들이 꽤 있을 것이다.
$$.print는 [API 문서](https://github.com/pldrjs/pldr.js/wiki/PldrJS)에서도 확인 가능하듯이, 콘솔창에 무언가를 출력하는 명령어이다.  
뭐 별로 하는게 없는 스크립트지만, `시작은 미약했으나 그 끝은 창대하리라`는 말이 있듯이, 나중에는 대형 스크립트도 탄생할 것이라고 나는 생각한다. ~~뭐 아니면 어쩔 수 없고~~
