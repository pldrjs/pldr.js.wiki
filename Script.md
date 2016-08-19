## 명령어
### PldrJS.Script.Event
하단에서는 on과 emit에 대해서만 기재하고 있습니다. 이외의 명령어는 [node.js API 문서](https://nodejs.org/api/events.html#events_class_eventemitter)를 참조하시기 바랍니다.

#### PldrJS.Script.Event.on(eventName, listener)
##### 매개변수
###### eventName: string
이벤트 이름

###### listener: function
실행될 리스너

##### 설명
주어진 이벤트 이름이 발생 시에 리스너가 주어진 매개변수를 가지고 호출됩니다.

#### PldrJS.Script.Event.emit(eventName, ...arguments)
##### 매개변수
###### eventName: string
이벤트 이름

###### ...arguments: any
전달될 매개변수

##### 설명
주어진 매개변수를 가지고 이벤트를 발생시킵니다.

#### 예제
```js
$$.Script.Event.on('hello', function(name){
    $$.print("Hello, " + name);
});

$$.Script.Event.on('hello', function(name){
    $$.print("Welcome, " + name);
});

$$.Script.Event.emit('hello', 'Khinenw');
// Hello, Khinenw
// Welcome, Khinenw
```

### PldrJS.Script.flush()
#### 설명
PldrJS.Script.saveData 혹은 PldrJS.Script.removeData로 인해 변경된 사항을 디스크에 기록합니다.  
이 명령어는 10초에 한번과 서버가 **정상적으로** 꺼질 때 자동으로 호출됩니다.  

### PldrJS.Script.saveData(scriptName, key, value)
#### 매개변수
##### scriptName: string
현재 실행되고 있는 스크립트의 이름

##### key: string
저장될 변수 이름

##### value: string
저장될 변수 값

#### 설명
파일에 변수를 저장합니다.
클래스나 함수 등은 저장할 수 없으며, object, boolean, Number, string, array 등만 저장할 수 있습니다.  
**`PldrJS.Script.flush()`가 호출되기 전까지는 파일에 저장되지 않습니다.**  
**PldrJS.Script.flush는 10초에 한번씩 자동으로 호출됩니다.**

### PldrJS.Script.loadData(scriptName, key)
#### 매개변수
##### scriptName: string
현재 실행되고 있는 스크립트의 이름

##### key: string
불러올 변수 이름

#### 설명
저장된 변수를 반환(any)합니다.
만약 저장되어있는 값이 없다면 undefined를 반환합니다.

### PldrJS.Script.removeData(scriptName, key)
#### 매개변수
##### scriptName: string
현재 실행되고 있는 스크립트의 이름

##### key: string
불러올 변수 이름

#### 설명
key와 같은 이름을 가지고 있는 저장된 변수를 지웁니다.  
**`PldrJS.Script.flush()`가 호출되기 전까지는 파일에 저장되지 않습니다.**  
**PldrJS.Script.flush는 10초에 한번씩 자동으로 호출됩니다.**  

## 변수
### PldrJS.Script.dataFile
#### 설명
데이터가 저장되는 파일(java.io.File)입니다.