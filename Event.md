## 명령어
### PldrJS.Event.emit(event)
#### 매개변수
##### event: ? extends cn.nukkit.event.Event
알릴 이벤트

#### 설명
이벤트를 발생시킵니다.

### PldrJS.Event.on(eventName, handler[, priority])
#### 매개변수
##### eventName: string
이벤트 이름 혹은 패키지명을 포함한 이벤트 클래스명

이벤트 이름 목록:
```
blockbreak
blockburn
blockform
blockgrow
blockplace
blockspread
blockupdate
chunkload
chunkpopulate
chunkunload
craftitem
creeperpower
datapacketreceive
datapacketsend
doortoggle
entityarmorchange
entityblockchange
entitycombust
entitycombustbyblock
entitycombustbyentity
entitydamage
entitydamagebyblock
entitydamagebychildentity
entitydamagebyentity
entitydeath
entitydespawn
entityexplode
entityexplosionprime
entityinventorychange
entitylevelchange
entitymotion
entityportalenter
entityregainhealth
entityshootbow
entityspawn
entityteleport
explosionprime
furnaceburn
furnacesmelt
inventoryclose
inventoryopen
inventorypickuparrow
inventorypickupitem
inventorytransaction
itemdespawn
itemframedropitem
itemspawn
leavesdecay
levelinit
levelload
levelsave
levelunload
lightningstrike
playerachievementawarded
playeranimation
playerbedenter
playerbedleave
playerbucket
playerbucketempty
playerbucketfill
playerchat
playerchunkrequest
playercommandpreprocess
playercreation
playerdeath
playerdropitem
playereatfood
playerfoodlevelchange
playergamemodechange
playerinteract
playerinvalidmove
playeritemconsume
playeritemheld
playerjoin
playerkick
playerlogin
playermessage
playermove
playerprelogin
playerquit
playerrespawn
playerteleport
playertogglesneak
playertogglesprint
plugindisable
pluginenable
potionapply
potioncollide
projectilehit
projectilelaunch
queryregenerate
redstoneupdate
remoteservercommand
servercommand
signchange
spawnchange
thunderchange
weatherchange
```

##### handler: function
해당 이벤트가 발생할 경우 이벤트 오브젝트를 매개변수로 호출될 함수.
해당 함수내에서 preventDefault()를 실행할 경우, event.setCancelled()와 동일한 기능을 실행합니다.

#### 설명
이벤트가 실행될 경우, handler를 실행시킵니다.

#### 예제
```js
$$.on('blockbreak', function(event){
    $$.print('블록 부수는 것이 방지되었습니다.');
    preventDefault();
});
```

### PldrJS.Event.getEvent(eventName)
#### 매개변수
##### eventName: string
얻어올 이벤트명

#### 설명
이벤트명으로 이벤트를 얻어옵니다.

#### 예제
```js
//플레이어가 터치할 경우
$$.Event.on('playerinteract', function(e){
	var player = e.getPlayer();

	//이벤트를 만들고
	var ExplosionPrimeEvent = $$.Event.getEvent('explosionprime');
	var myEvent = new ExplosionPrimeEvent(player, 5);
	myEvent.setBlockBreaking(false);

	//이벤트를 전달함
	$$.Event.emit(myEvent);

	if(!myEvent.isCancelled()){
		$$.Level.explode($$.Player.level(player), $$.Player.x(player), $$.Player.y(player), $$.Player.z(player), 5, false);
	}
});
```