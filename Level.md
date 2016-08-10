## 명령어
### PldrJS.Level.addParticle(level, type, x, y, z[, data])

#### 매개변수
##### level: cn.nukkit.level.Level
파티클이 생길 월드

##### type: PldrJS.ParticleType
파티클 타입.  
자세한 내용은 [ParticleType 문서](https://github.com/pldrjs/pldr.js/wiki/ParticleType) 참조

##### x: Number
파티클의 x좌표

##### y: Number
파티클의 y좌표

##### z: Number
파티클의 z좌표

##### data: Number
선택사항.  
파티클의 데이터  
이것은 파티클마다 다르며, 대부분은 크기를 의미합니다.

#### 설명
월드의 주어진 위치에 파티클 효과를 생성합니다.

### PldrJS.Level.addColoredParticle(level, x, y, z, a, r, g, b)
#### 매개변수
##### level: cn.nukkit.level.Level
파티클이 생길 월드

##### x: Number
파티클의 x좌표

##### y: Number
파티클의 y좌표

##### z: Number
파티클의 z좌표

##### a: Number
파티클의 투명도 (0~255)

##### r: Number
파티클의 RGB 색상 중 R (0~255)

##### g: Number
파티클의 RGB 색상 중 G (0~255)

##### b: Number
파티클의 RGB 색상 중 B (0~255)

#### 설명
색깔을 가진 dust 파티클을 주어진 위치에 생성합니다.

### PldrJS.Level.setTile(level, x, y, z, id, damage)
#### 매개변수
##### level: cn.nukkit.level.Level
블럭을 설정할 월드

##### x: Number
블럭의 x좌표

##### y: Number
블럭의 y좌표

##### z: Number
블럭의 z좌표

##### id: Number
블럭 ID

##### damage: Number
블럭 데미지

#### 설명
지정된 위치의 블럭을 주어진 블럭으로 설정합니다.

### PldrJS.Level.getTile(level, x, y, z)
#### 매개변수
##### level: cn.nukkit.level.Level
가져올 블럭의 월드

##### x: Number
블럭의 x좌표

##### y: Number
블럭의 y좌표

##### z: Number
블럭의 z 좌표

#### 설명
해당 좌표의 블럭 개체(cn.nukkit.block.Block)을 반환합니다

#### 예시
```js
var block = $$.Level.getTile($$.Level.getLevel('world'), 128, 128, 128);
$$.print('BlockId: ' + block.getId());
$$.print('Damage: ' + block.getDamage());
$$.print('Block Name: ' + block.getName());
```

### PldrJS.Level.explode(level, x, y, z, radius, destroyBlock)
#### 매개변수
##### level: cn.nukkit.level.Level
폭발을 일으킬 월드

##### x: Number
폭발을 일으킬 x좌표

##### y: Number
폭발을 일으킬 y좌표

##### z: Number
폭발을 일으킬 z좌표

##### radius: Number
폭발 반경

##### destroyBlock: boolean
만약, destoryBlock이 true일 경우에는 지형파괴가 일어납니다.

#### 설명
월드에 ~~폭렬마법~~폭발을 일으킵니다.

### PldrJS.Level.getLevel(levelName)
#### 매개변수
##### levelName: string
가져올 레벨 이름

#### 설명
해당 폴더이름을 가진 월드를 가져와 반환(cn.nukkit.level.Level)합니다.

### PldrJS.Level.getName(level)
#### 매개변수
##### level: cn.nukkit.level.Level
이름을 얻어올 레벨 이름

#### 설명
해당 레벨의 폴더이름을 반환합니다.