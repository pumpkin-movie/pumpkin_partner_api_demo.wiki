### 示例  
> pumpkin://vcinema.cn?path=source/movie&params=SHORT_PATH%3DWSWE%26ALBUM_ID%3D22472%26VIEW_SOURCE%3D100

host路径：pumpkin://vcinema.cn  
两个参数： path；params

|参数|内容|讲解|
|---|---|---|
|action|com.vcinema.client.tv.scheme.splash|必传
|path|见下|代表跳转页面
|params|见下|代表该页面需要的参数


#### path
|参数|讲解|
|---|---|
|source/movie|影片详情
|source/movie/player|影片播放页面

#### params
|参数|讲解|
|---|---|
| ALBUM_ID | 影片id（必传）
| VIEW_SOURCE | 三方标志，南瓜产品提供（必传）
| SHORT_PATH | 短路径返回（视情况）
| SEASON_ID | 季id（视情况，且此id在详情页面无效）
| PART_ID | 集id（视情况，且此id在详情页面无效）


### 影片详情页面  
(___)  替换成正确数据
``` java
String finalUriString = "pumpkin://vcinema.cn?
path=source/movie&params=SHORT_PATH%3DWSWE%26ALBUM_ID%3D(___)%26VIEW_SOURCE%3D(___)";
Intent intent = new Intent();
intent.setAction(com.vcinema.client.tv.scheme.splash);
intent.setData(Uri.parse(finalUriString));
startActivity(intent);
```
``` java
如不需要短路径退出
String finalUriString = "pumpkin://vcinema.cn?path=source/movie&params=ALBUM_ID%3D(___)%26VIEW_SOURCE%3D(___)"
```

### 影片播放页面  
(___)  替换成正确数据
``` java
String finalUriString = "pumpkin://vcinema.cn?
path=source/movie/player&params=SHORT_PATH%3DWSWE%26SEASON_ID%3D(___)
%26PART_ID%3D(___)%26ALBUM_ID%3D(___)%26VIEW_SOURCE%3D(___)";
Intent intent = new Intent();
intent.setAction(com.vcinema.client.tv.scheme.splash);
intent.setData(Uri.parse(finalUriString));
startActivity(intent);
```
``` java
如不需要短路径退出
String finalUriString = "pumpkin://vcinema.cn?
path=source/movie/player&params=SEASON_ID%3D(___)%26PART_ID%3D(___)%26ALBUM_ID%3D(___)%26VIEW_SOURCE%3D(___)"

如不需要定位到具体季集
String finalUriString = "pumpkin://vcinema.cn?
path=source/movie/player&params=ALBUM_ID%3D(___)%26VIEW_SOURCE%3D(___)"

如仅需要短路径退出，不需要定位具体季集
String finalUriString = "pumpkin://vcinema.cn?
path=source/movie/player&params=SHORT_PATH%3DWSWE%26ALBUM_ID%3D(___)%26VIEW_SOURCE%3D(___)"
```