## 명령어
### PldrJS.Player.getCarriedItem(player)
#### 매개변수
##### player: cn.nukkit.Player
들고있는 아이템을 가져올 플레이어

#### 설명
player가 들고 있는 아이템을 가져와 반환(cn.nukkit.item.Item)합니다.

#### 예시
```js
$$.print($$.Player.getCarriedItem($$.Player.getPlayerEnt('Khinenw')).getId()); //들고있는 아이템ID을 출력합니다.
```

### PldrJS.Player.x, PldrJS.Player.y, PldrJS.Player.z
#### 설명
각각 PldrJS.Entity.x, PldrJS.Entity.y, PldrJS.Entity.z의 별칭입니다.

### PldrJS.Player.setX, PldrJS.Player.setY, PldrJS.Player.setZ
#### 설명
각각 PldrJS.Entity.setX, PldrJS.Entity.setY, PldrJS.Entity.setZ의 별칭입니다.

### PldrJS.Player.getY, PldrJS.Player.getY, PldrJS.Player.getZ
#### 설명
각각 PldrJS.Entity.getY, PldrJS.Entity.getY, PldrJS.Entity.getZ의 별칭입니다.

### PldrJS.Player.velX, PldrJS.Player.velY, PldrJS.Player.velZ
#### 설명
각각 PldrJS.Entity.velX, PldrJS.Entity.velY, PldrJS.Entity.velZ의 별칭입니다.

### PldrJS.Player.setVelX, PldrJS.Player.setVelY, PldrJS.Player.setVelZ
#### 설명
각각 PldrJS.Entity.setVelX, PldrJS.Entity.setVelY, PldrJS.Entity.setVelZ의 별칭입니다.

### PldrJS.Player.getVelX, PldrJS.Player.getVelY, PldrJS.Player.getVelZ
#### 설명
각각 PldrJS.Entity.getVelX, PldrJS.Entity.getVelY, PldrJS.Entity.getVelZ의 별칭입니다.

### PldrJS.Player.pitch, PldrJS.Player.yaw
#### 설명
각각 PldrJS.Entity.pitch, PldrJS.Entity.yaw 의 별칭입니다.

### PldrJS.Player.getPitch, PldrJS.Player.getYaw
#### 설명
각각 PldrJS.Entity.getPitch, PldrJS.Entity.getYaw 의 별칭입니다.

### PldrJS.Player.setPitch, PldrJS.Player.setYaw
#### 설명
각각 PldrJS.Entity.setPitch, PldrJS.Entity.setYaw 의 별칭입니다.

### PldrJS.Player.level, PldrJS.Player.getLevel, PldrJS.Player.setLevel
#### 설명
각각 PldrJS.Entity.level 의 별칭입니다.

### PldrJS.Player.getPlayerEnt(playerName)
#### 매개변수
##### playerName: string
얻어올 플레이어의 이름

#### 설명
해당 이름을 가진 플레이어를 반환(cn.nukkit.Player)합니다.

### PldrJS.Player.getPlayers()
#### 설명
서버에 있는 모든 플레이어들의 목록을 반환(cn.nukkit.Player[])합니다.

### PldrJS.Player.addItemInventory(player, id, count, damage)
#### 매개변수
##### player: cn.nukkit.Player
아이템을 줄 플레이어

##### id: Number
줄 아이템 ID

##### count: Number
줄 아이템 수량

##### damage: Number
줄 아이템 데미지

#### 설명
플레이어에게 주어진 아이템을 지급합니다.

### PldrJS.Player.clientMessage(player, message)
#### 매개변수
##### player: cn.nukkit.Player
말할 대상

##### message: string
말할 내용

#### 설명
주어진 플레이어에게 message를 말합니다.

### PldrJS.Player.showTipMessage(player, message)
#### 매개변수
##### player: cn.nukkit.Player
말할 대상

##### message: string
말할 내용

#### 설명
주어진 플레이어에게 message를 팁으로 말합니다.

### PldrJS.Player.showPopupMessage(player, message)
#### 매개변수
##### player: cn.nukkit.Player
말할 대상

##### message: string
말할 내용

#### 설명
주어진 플레이어에게 message를 팝업으로 말합니다.