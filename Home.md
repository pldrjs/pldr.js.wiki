pldr.js 위키에 오신 것을 환영합니다!  
----
pldr.js는 [Nukkit](https://nukkit.io)에서 JavaScript로 짜여진 스크립트를 로딩할 수 있게 해주는 플러그인입니다.  

API에 대해서는 [해당 문서](https://github.com/pldrjs/pldr.js/wiki/API)를 참조해주세요.

스크립트 짜는 법에 대해서 알고싶으신 분은 [튜토리얼](https://github.com/pldrjs/pldr.js/wiki/Tutorial)을 참조해주세요.

## pldr.js 프로젝트에 Pull Request 할 시 주의사항
 * 이 프로젝트는 서브모듈을 포함하며, 클론할 때 서브모듈까지 같이 클론해주셔야 합니다.
 * 이 프로젝트는 grunt를 사용하며, 클론 후 `$ npm install`로 인스톨 해주셔야 합니다.
 * 메인 폴더 외에도 src/main/resources에 package.json이 있으므로 이곳에서도 `$ npm install`을 실행시켜주셔야 합니다.
 * `$ mvn install` 실행 전에 src/main/resources 폴더의 node_modules 폴더를 압축해서 default_modules.zip 을 만들어 주세요.
 * `$ grunt test` 명령어로 쉽게 js 파일 변동시 nukkit/script에 반영이 가능합니다.
 * 커밋 전에 `$ grunt dist` 명령어를 실행시켜주세요.