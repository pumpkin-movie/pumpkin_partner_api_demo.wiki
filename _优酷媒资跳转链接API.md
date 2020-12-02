# 南瓜电影 媒资跳转链接 API

编写者: 韩张钞 

联系人：王永

联系方式: `wangyong@vcinema.cn` / `13466536112`


## 获取媒资跳转链接 API

#### API 地址及校验信息: 

```
测试地址：https://dev-environmental.vcinema.cn:3505/mvoie/redirect_link
测试PID：TEST_PID
测试PID access secret：TEST_ACCESS_SECRET
```

请联系后获取详细内容

```
正式接口地址：
PID：
PID access secret:
```

#### 请求方式: `GET`

#### 传入参数:

序号  | 字段名称 |   类型   | 备注
---- | ------- | ------ | -----
  1  | pid     | string  | 合作方ID
  2  | version | string | 接口版本，默认v1
  3  | timestamp | long   | 当前时间戳
  4  | signature_nonce  | string | 随机数
  5  | format  | string |  返回类型 标准参数：JSON
  6  | sign | string | sign 签名，加密方式请查看DEMO
  7  | movie_type| int | 电影类型，1: 电影 2：季播剧
  8  | movie_id | int | 播放目标的媒资 id（电影类型即为电影的 id，季播剧为集的 id）
  9  | movie_season_id| int | **非必传**，季的 id（如果是媒资是季播剧时需要）
  10  | movie_top_id| int | **非必传**，顶层媒资的 id（如果是媒资是季播剧时需要）

### 返回信息:

##### 成功

`HTTP Status Code` : `200`

##### 响应示例
``` json
{
    "message":"获取成功",
    "content":{
        "full_url":"https://h5-common.vcinema.cn/movie/index.html?movie_id=30414&user_id=7920738&share_timestamp=1606186205453&encrypt_key=2gR8w7w93HMqlpBg1WjZ5GQbfZk%3D&phone=155****7463&share_key=MXOeY6FfhVXBcOgsfKUzNeQOCQw%3D"
    },
    "status_code":200,
    "timestamp":"1517453525849",
    "date":"2018-02-01 10:52:05"
}
```

参数说明:

##### 内容信息:

序号  | 字段名称 |   类型   | 备注
---- | ------- | ------ | -----
  1  | full_url | string  | 播放跳转完整的路径



  ##### 异常示例
  ```
  {
     status_code: 17007
     message: pid错误或无此接口调用权限
     content: {}
     timestamp: 1557492848602
     date: 2019-05-10 20:54:08
   }
  ```
  
 ##### 业务错误码
 序号  | 错误码 |   错误描述   | 解决方案
 ---- | ------- | ------ | -----
   1  | 17007 | 参数错误  | 检查请求参数，修改后重新发起请求
   2  | 17006 | sign 不正确 | 传入的 sign 错误，请修正
