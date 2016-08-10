## 명령어
### PldrJS.Event.emit(event)
#### 매개변수
##### event: ? extends cn.nukkit.event.Event
알릴 이벤트

#### 설명
이벤트를 발생시킵니다.

### PldrJS.Event.on(eventName, handler[, priority])
#### 매개변수
##### eventName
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