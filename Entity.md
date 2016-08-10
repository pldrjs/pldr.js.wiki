## 명령어
### PldrJS.Entity.x(entity[, value]), PldrJS.Entity.y(entity[, value]), PldrJS.Entity.z(entity[, value])
#### 매개변수
##### entity: cn.nukkit.entity.Entity
x(혹은 y, z) 좌표를 구하거나 설정할 엔티티

##### value: Number
선택사항.
x(혹은 y, z) 좌표

#### 설명
x(혹은 y, z) 좌표를 구할수도, 설정할 수도 있는 함수입니다.
만약 value 매개변수가 없다면 x(혹은 y, z) 좌표를 반환하고, value 매개변수가 있다면 x(혹은 y, z) 좌표를 설정합니다.

#### 예제
```js
$$.Event.on('entitydeath', function(e){
    $$.print($$.Entity.x(e.getEntity())); //엔티티의 x 좌표를 출력
    $$.Entity.y(e.getEntity(), 128); //엔티티의 y 좌표를 128로 설정
});
```

### PldrJS.Entity.setX, PldrJS.Entity.setY, PldrJS.Entity.setZ
#### 설명
각각 PldrJS.Entity.x, PldrJS.Entity.y, PldrJS.Entity.z 의 별칭

### PldrJS.Entity.getX, PldrJS.Entity.getY, PldrJS.Entity.getZ
#### 설명
각각 PldrJS.Entity.x, PldrJS.Entity.y, PldrJS.Entity.z 의 별칭

### PldrJS.Entity.pitch(entity[, value]), PldrJS.Entity.yaw(entity[, value])
##### entity: cn.nukkit.entity.Entity
pitch(혹은 yaw)를 구하거나 설정할 엔티티

##### value: Number
선택사항.
pitch(혹은 yaw)값

#### 설명
pitch(혹은 yaw) 회전을 구할수도, 설정할 수도 있는 함수입니다.
만약 value 매개변수가 없다면 pitch(혹은 yaw)를 반환하고, value 매개변수가 있다면 pitch(혹은 yaw)를 설정합니다.

Pitch와 Yaw에 대한 설명은 하단의 그림을 참조하세요.
![Pitch, Yaw](https://upload.wikimedia.org/wikipedia/commons/thumb/c/c1/Yaw_Axis_Corrected.svg/500px-Yaw_Axis_Corrected.svg.png)

#### 예제
```js
$$.Event.on('entitydeath', function(e){
    $$.print($$.Entity.pitch(e.getEntity())); //엔티티의 pitch를 출력
    $$.Entity.yaw(e.getEntity(), 0); //엔티티의 yaw를 0도로 설정
});
```

### PldrJS.Entity.setPitch, PldrJS.Entity.setYaw
#### 설명
각각 PldrJS.Entity.pitch, PldrJS.Entity.yaw 의 별칭

### PldrJS.Entity.getPitch, PldrJS.Entity.setPitch
#### 설명
각각 PldrJS.Entity.pitch, PldrJS.Entity.yaw 의 별칭

### PldrJS.Entity.velX(entity[, vel]), PldrJS.Entity.velY(entity[, vel]), PldrJS.Entity.velZ(entity[, vel])
##### entity: cn.nukkit.entity.Entity
속도를 구하거나 설정할 엔티티

##### vel: Number
선택사항.
x(혹은 y, z) 속도

#### 설명
x(혹은 y, z)축을 향한 속도를 구할 수도, 설정할 수도 있는 함수입니다.
만약 vel 매개변수가 없다면 x(혹은 y, z) 속도를 반환하고, vel 매개변수가 있다면 x(혹은 y, z) 속도를 설정합니다.

#### 예제
```js
$$.Event.on('entitydamage', function(e){
    $$.print($$.Entity.velX(e.getEntity())); //엔티티의 x축 속도를 반환
    $$.Entity.velY(e.getEntity(), 5.0); //엔티티를 y축 방향으로 띄움
});
```

### PldrJS.Entity.setVelX, PldrJS.Entity.setVelY, PldrJS.Entity.setVelZ
#### 설명
각각 PldrJS.Entity.velX, PldrJS.Entity.velY 의 별칭

### PldrJS.Entity.getVelX, PldrJS.Entity.getVelY, PldrJS.Entity.getVelZ
#### 설명
각각 PldrJS.Entity.velX, PldrJS.Entity.velY 의 별칭

### PldrJS.Entity.teleport(entity, x, y, z)
#### 매개변수
##### entity: cn.nukkit.entity.Entity
이동시킬 엔티티

##### x: Number
도착장소의 x 좌표

##### y: Number
도착장소의 y 좌표

##### z: Number
도착장소의 z 좌표

#### 설명
엔티티를 주어진 x, y, z 좌표로 이동시킵니다.
x, y, z를 한번에 설정할 경우 이 명령어가 더 빠르기 때문에, 따로 x, y, z를 호출하는 것 대신 이 명령어를 호출하는 것을 추천드립니다.

#### 예제
```js
$$.Event.on('entitydamage', function(e){
    $$.Entity.teleport(e.getEntity(), 128, 128, 128); //(128, 128, 128)로 이동시킴
});
```

### PldrJS.Entity.level(entity[, level])
#### 매개변수
##### entity: cn.nukkit.entity.Entity
존재하는 월드를 구하거나 설정할 엔티티

##### level: cn.nukkit.level.Level
선택사항.
이동시킬 월드

#### 설명
엔티티가 있는 월드를 구할 수도, 설정할 수도 있는 함수입니다.
만약 level 매개변수가 없다면 현재 있는 월드를 반환하고, level 매개변수가 있다면 해당 월드로 이동합니다.

### PldrJS.Entity.setLevel
#### 설명
PldrJS.Entity.level 의 별칭

### PldrJS.Entity.getLevel
#### 설명
PldrJS.Entity.level 의 별칭

