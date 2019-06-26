### 三种对接方式
您好，请按照您所支持的格式寻找相应文档  
[第一种 Intent's bundle include 元数据](https://github.com/pumpkin-movie/pumpkin_partner_api_demo/wiki/TV-三方调起-Intent's-bundle-include-元数据)  
[第二种 Intent's bundle include Json](https://github.com/pumpkin-movie/pumpkin_partner_api_demo/wiki/TV-三方调起-Intent's-bundle-include-Json)  
[第三种 Scheme协议](https://github.com/pumpkin-movie/pumpkin_partner_api_demo/wiki/TV-三方调起-Scheme协议)  
> 下方给出每种方式对应的android原生代码
### android代码
#### 第一种 Intent's bundle include 元数据
``` java
Intent intent = new Intent();
intent.setAction(com.vcinema.client.tv.launcher.splash.bundle);
intent.putExtra(key, value);
intent.putExtra(key, value);
startActivity(intent);
```
#### 第二种 Intent's bundle include Json
``` java
Intent intent = new Intent();
intent.setAction(xxx);
intent.putExtra("xxx", jsonStr);
startActivity(intent);
```
#### 第三种 scheme协议
``` java
Intent intent = new Intent();
intent.setAction(xxx);
intent.setData(Uri.parse(uri));
startActivity(intent);
```

### 版本日志  
#### 3.1.5
跳转影片播放页面功能：扩展电视剧具体季集跳转，即支持传递季id与集id，进行电视剧选集。此前版本不支持电视剧选集功能