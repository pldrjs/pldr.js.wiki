## 명령어
### PldrJS.disabled(handler)
#### 매개변수
##### handler: function
PldrJS 플러그인이 비활성화 될 때 호출되는 함수

>주의: disabled 가 호출되었다고 항상 서버가 꺼졌다고 확언할 수는 없습니다. 플러그인 관리 플러그인이 PldrJS 플러그인만을 비활성화 할 수도 있습니다.

#### 설명
PldrJS 플러그인이 비활성화 될 때 주어진 handler를 호출합니다.

#### 예시
```js
$$.disabled(function(){
    $$.print("PldrJS 플러그인이 비활성화 되었습니다.");
});
```

### PldrJS.modTick(handler)
#### 매개변수
##### handler: function
1틱마다 호출될 함수

#### 설명
1틱 (20ms)마다 handler가 호출됩니다.

#### 예시
```js
$$.modTick(function(){
    $$.print("1 tick!");
});
```

### PldrJS.command(name, handler)
#### 매개변수
##### name: function
명령어의 이름

##### handler: function
명령어가 실행될 경우 호출 될 함수

#### 설명
특정 이름을 가진 명령어가 실행될 경우 handler를 command, sender, label, args를 매개변수로 실행시킵니다.
먼저 registerCommand가 선행되어야합니다.

#### 예시
```js
$$.command('hello', function(name, sender, label, args){
    sender.sendMessage("안녕하세요?");
});
```

### PldrJS.getPlugin()
#### 설명
PldrJS 플러그인을 반환합니다.

#### 예시
```js
$$.print($$.getPlugin().getName()); //PldrJS
```

### PldrJS.getServer()
#### 설명
Server 인스턴스를 반환합니다.

### PldrJS.getPlguinManager()
#### 설명
PluginManager 인스턴스를 반환합니다.

### PldrJS.print(text)
#### 매개변수
##### text: string
콘솔에 출력될 텍스트입니다.

#### 설명
서버창에 text를 출력합니다

#### 예시
```js
$$.print("Hello, World!");
```

### PldrJS.registerCommand(command, description, usage)
#### 매개변수
##### command: string
명령어 이름. 예를 들어, 'name'으로 설정했다면 /name 으로 명령어가 실행됩니다.

##### description: string
명령어 설명

##### usage: string
명령어 사용법

#### 설명
주어진 이름의 명령어를 등록합니다. 등록된 명령어가 사용되는 것은 PldrJS.command 명령어를 통해 리스너를 등록시키는 것으로 알 수 있습니다.

#### 예시
```js
$$.registerCommand("hello", "'Hello, 이름'을 말합니다.", "/hello [당신의 이름]");
$$.command('hello', function(name, sender, label, args){
    sender.sendMessage("Hello, " + args[0]);
});
```

### PldrJS.saveData
#### 설명
PldrJS.Script.saveData의 별칭입니다.

### PldrJS.loadData
#### 설명
PldrJS.Script.loadData의 별칭입니다.

### PldrJS.removeData
#### 설명
PldrJS.Script.removeData의 별칭입니다.

## 변수
### PldrJS.console
#### 설명
`$$.getPlugin().getLogger()` 와 동일합니다.

#### 예시
```js
$$.console.info("Hello, World!");
```

### PldrJS.GUIEnabled
#### 설명
JavaFX 스테이지 사용이 가능할 경우 true, 아닐경우 false입니다.

### PldrJS.Stage
#### 설명
제공되는 JavaFX 스테이지 입니다.
PldrJS.GUIEnabled가 false일 경우 PldrJS.Stage는 undefined입니다.

#### 예시
```js
var $ = new JavaImporter(javafx.scene, javafx.scene.layout, javafx.scene.control);

var pane = new $.GridPane();
pane.add(new $.Label("Hello, World!"), 0, 0);

var scene = new $.Scene(pane);

$$.Stage.setScene(scene);
$$.Stage.setTitle("Hello, World!");
$$.Stage.show();
```