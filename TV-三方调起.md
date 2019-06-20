您好，请按照您所支持的格式寻找相应文档
[第一种 Intent's bundle include 元数据](https://github.com/pumpkin-movie/pumpkin_partner_api_demo/blob/master/doc/pumpkin_partner_third_pay_notify.md)
``` java
第一种 Intent's bundle include 元数据
Intent intent = new Intent();
intent.setAction(com.vcinema.client.tv.launcher.splash.bundle);
intent.putExtra(key, value);
intent.putExtra(key, value);
startActivity(intent);

```
``` java
第二种 Intent's bundle include Json
Intent intent = new Intent();
intent.setAction(xxx);
intent.putExtra("xxx", jsonStr);
startActivity(intent);
```
``` java
第三种 scheme协议
Intent intent = new Intent();
intent.setAction(xxx);
intent.setData(Uri.parse(uri));
startActivity(intent);
```