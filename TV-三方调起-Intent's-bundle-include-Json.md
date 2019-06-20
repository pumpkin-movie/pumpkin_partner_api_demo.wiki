## 参数解释  
### Intent参数  
|参数|内容|讲解|
|---|---|---|
|action|com.vcinema.client.tv.launcher.splash|必传
|extra|value／extras|key值任选一个，不可拓展
### json中的参数
|参数|含义|
|---|---|
| TYPE |影片详情：1；播放页面：11（必传）
| ALBUM_ID | 影片id（必传）
| VIEW_SOURCE | 三方标志，南瓜产品提供（必传）
| SHORT_PATH | 短路径返回（视情况）
| SEASON_ID | 季id（视情况，且此id在详情页面无效）
| PART_ID | 集id（视情况，且此id在详情页面无效）
### 影片详情页面
``` java
ComponentName componentName = new ComponentName("com.vcinema.client.tv", "com.vcinema.client.tv.activity.SplashActivity");
Intent intent = new Intent();
intent.setAction(com.vcinema.client.tv.launcher.splash);
intent.putExtra("value", {"TYPE":1,"ALBUM_ID":22472,"VIEW_SOURCE":"100","SHORT_PATH":"WSWE"});
intent.setComponent(componentName);
startActivity(intent);
```
>如不需要短路径退出，json可以这样设置{"TYPE":1,"ALBUM_ID":22472,"VIEW_SOURCE":"100"}

### 影片播放页面
``` java
ComponentName componentName = new ComponentName(
                    "com.vcinema.client.tv", "com.vcinema.client.tv.activity.SplashActivity");
Intent intent = new Intent();
intent.setAction(com.vcinema.client.tv.launcher.splash);
intent.putExtra("value", {"TYPE":11,"SHORT_PATH":"WSWE","ALBUM_ID":22472,"VIEW_SOURCE":"100"});
intent.setComponent(componentName);
startActivity(intent);
```
> 如不需要短路径退出，json可以这样设置{"TYPE":11,"ALBUM_ID":22472,"VIEW_SOURCE":"100"}  
如需要启动电视剧播放，并需要定位到具体某季某集，则需要
{"TYPE":11,"SEASON_ID":22473,"SHORT_PATH":"WSWE","PART_ID":22475,"ALBUM_ID":22472,"VIEW_SOURCE":"100"}

#### 扩展  
android使用action即可定位到具体应用，所以可以放弃类名字段
``` java
Intent intent = new Intent();
intent.setAction(com.vcinema.client.tv.launcher.splash);
intent.putExtra("value", {"TYPE":11,"SHORT_PATH":"WSWE","ALBUM_ID":22472,"VIEW_SOURCE":"100"});
startActivity(intent);
```