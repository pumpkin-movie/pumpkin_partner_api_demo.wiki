## 参数解释  
|参数|内容|限制|
|---|---|---|
|action|com.vcinema.client.tv.launcher.splash.bundle|必传
| TYPE |影片详情：1；播放页面：11|必传
| ALBUM_ID | 影片id|必传
| VIEW_SOURCE | 三方标志，南瓜产品提供|必传
| SHORT_PATH | 短路径返回|视情况
| SEASON_ID | 季id|视情况，且此id在详情页面无效
| PART_ID | 集id|视情况，且此id在详情页面无效

### 影片详情页面
``` java
ComponentName componentName = new ComponentName(
                    "com.vcinema.client.tv", "com.vcinema.client.tv.activity.SplashActivity");
Intent intent = new Intent();
intent.setAction(com.vcinema.client.tv.launcher.splash.bundle);
intent.putExtra("TYPE", 1);
intent.putExtra("SHORT_PATH", WSWE);//如不需要短路径功能，删除该行
intent.putExtra("ALBUM_ID", 22472);
intent.putExtra("VIEW_SOURCE", 100);
intent.setComponent(componentName);
startActivity(intent);
```
### 影片播放页面
``` java
ComponentName componentName = new ComponentName(
                    "com.vcinema.client.tv", "com.vcinema.client.tv.activity.SplashActivity");
Intent intent = new Intent();
intent.setAction(com.vcinema.client.tv.launcher.splash.bundle);
intent.putExtra("TYPE", 11);
intent.putExtra("SHORT_PATH", WSWE);//如不需要短路径功能，删除该行
intent.putExtra("ALBUM_ID", 22472);
intent.putExtra("VIEW_SOURCE", 100);
intent.putExtra("SEASON_ID", 22473);//如不需要定位具体季集，删除这两行
intent.putExtra("PART_ID", 22475);//如不需要定位具体季集，删除这两行
intent.setComponent(componentName);
startActivity(intent);
```

#### 简化  
android使用action即可定位到具体应用，所以可以放弃类名字段  
如简化后的影片详情
``` java
Intent intent = new Intent();
intent.setAction(com.vcinema.client.tv.launcher.splash.bundle);
intent.putExtra("TYPE", 1);
intent.putExtra("SHORT_PATH", WSWE);//如不需要短路径功能，删除该行
intent.putExtra("ALBUM_ID", 22472);
intent.putExtra("VIEW_SOURCE", 100);
startActivity(intent);
```