# 南瓜电影 媒资内容对接 API

编写者: 韩张钞 

联系人：王永

联系方式: `wangyong@vcinema.cn` / `13466536112`

## 获取媒资变动内容列表
备注：第一次请求该接口时获取的数据为全量的线上媒资内容

#### API 地址及校验信息: 

```
测试地址：https://dev-environmental.vcinema.cn:3505/movie/change_list
测试PID：TEST_PID
测试PID access secret：TEST_ACCESS_SECRET
```

请联系后获取详细内容
......................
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
  5  | format    | string |  返回类型 标准参数：JSON
  6  | sign | string | sign 签名，加密方式请查看DEMO
  
##### 响应示例
``` json
{
    "message":"获取成功",
    "content":{
        "online_movies":[
            {
                "movie_country":"港澳台",
                "movie_name":"英雄本色3",
                "episode_num":1,
                "movie_id":"10093",
                "movie_director":"徐克",
                "movie_language":"汉语",
                "horizontal_pic":"http://movie.image.vcinema.com.cn/iGx8BVvWmaLmi1Iw4Qa8fIbk.png?imageMogr2/auto-orient/thumbnail/1080x608!",
                "movie_year":"1989",
                "movie_alias":"英雄本色Ⅲ,A Better Tomorrow III,A Better Tomorrow 3: Love and Death in Saigon",
                "movie_type":"1",
                "vertical_pic":"http://movie.image.vcinema.com.cn/0rjvc2zpP3Bx09EXY7n9lM2I.png?imageMogr2/auto-orient/thumbnail/300x400!",
                "online_status":"ONLINE",
                "movie_title":"不光是经典",
                "movie_desc":"Mark哥和志民是堂兄弟，两人是越南华侨，现正在香港发展。岂料越战打响，两人都十分担心仍然居住在越南西贡的志民父亲松叔的安危，为了凑足钱将志民父亲接到香港，两人决定帮当地黑帮走私军火到越南......",
                "movie_actor":"周润发,梅艳芳,梁家辉,张可颐,时任三郎,石坚,郑伟伦",
                "movie_name_english":"Ying hung boon sik III: Zik yeung ji gor"
            },
            {
                "online_status":"ONLINE",
                "movie_country":"英国",
                "movie_name":"不可遗忘",
                "episode_num":2,
                "movie_id":"10371",
                "movie_director":"Andy Wilson",
                "movie_title":"法网恢恢 疏而不漏",
                "movie_desc":"是以调查陈年旧案为主题的英国罪案剧。",
                "movie_actor":"Tim Faraday,Matthew Wilson,Nicola Walker,Sanjeev Bhaskar,Aasiya Shah,Lorraine Ashbourne,Will Brown,Jodie Tyack,Rosie Cavaliero,Louiza Patikas,Carolina Main,Bryony Hannah,Peter Egan,Douglas Hodge,Alex Lowe,Jonathan Harden,Tom Courtenay,Gemma Jones,Dominic Power,Adam Astill",
                "movie_seasons":[
                    {
                        "movie_country":"英国",
                        "total_parts":7,
                        "movie_name":"不可遗忘第2季",
                        "movie_id":"10372",
                        "movie_director":"Andy Wilson",
                        "movie_title":"陈年死尸调查出惊天秘密",
                        "movie_desc":"伦敦的利河里打捞起一个旅行箱，里面蜷成一团的尸骨已有近三十年。从遗留的手表和Call机开始追查，几个拥有各自成功人生的角色浮出水面...",
                        "movie_actor":"Tim Faraday,Matthew Wilson,Nicola Walker,Sanjeev Bhaskar,Aasiya Shah,Lorraine Ashbourne,Will Brown,Jodie Tyack,Rosie Cavaliero,Louiza Patikas,Carolina Main,Bryony Hannah,Peter Egan,Douglas Hodge,Alex Lowe",
                        "movie_name_english":"Unforgotten Season 2",
                        "movie_language":"英语",
                        "season_parts":[
                            {
                                "movie_number":"1",
                                "movie_id":"10373"
                            },
                            {
                                "movie_number":"2",
                                "movie_id":"10374"
                            },
                            {
                                "movie_number":"3",
                                "movie_id":"10375"
                            },
                            {
                                "movie_number":"4",
                                "movie_id":"10376"
                            },
                            {
                                "movie_number":"5",
                                "movie_id":"10377"
                            },
                            {
                                "movie_number":"6",
                                "movie_id":"10378"
                            },
                            {
                                "movie_number":"7",
                                "movie_id":"10769"
                            }
                        ],
                        "movie_year":"2017",
                        "movie_alias":"未遗忘的事 第二季",
                        "movie_type":"2"
                    }
                ],
                "movie_name_english":"Unforgotten",
                "movie_language":"英语",
                "horizontal_pic":"http://movie.image.vcinema.com.cn/VVtPefbhBDW6NKAwfUN6RKky.png?imageMogr2/auto-orient/thumbnail/1080x608!",
                "movie_year":"2015",
                "movie_alias":"未遗忘的事",
                "movie_type":"2",
                "vertical_pic":"http://movie.image.vcinema.com.cn/rU1xCnhV4bBnT4XmuGAwKwnQ.png?imageMogr2/auto-orient/thumbnail/300x400!"
            }
        ],
        "update_movies":[
            {
                "movie_country":"港澳台",
                "movie_name":"英雄本色3",
                "episode_num":1,
                "movie_id":"10093",
                "movie_director":"徐克",
                "movie_language":"汉语",
                "horizontal_pic":"http://movie.image.vcinema.com.cn/iGx8BVvWmaLmi1Iw4Qa8fIbk.png?imageMogr2/auto-orient/thumbnail/1080x608!",
                "movie_year":"1989",
                "movie_alias":"英雄本色Ⅲ,A Better Tomorrow III,A Better Tomorrow 3: Love and Death in Saigon",
                "movie_type":"1",
                "vertical_pic":"http://movie.image.vcinema.com.cn/0rjvc2zpP3Bx09EXY7n9lM2I.png?imageMogr2/auto-orient/thumbnail/300x400!",
                "online_status":"ONLINE",
                "movie_title":"不光是经典",
                "movie_desc":"Mark哥和志民是堂兄弟，两人是越南华侨，现正在香港发展。岂料越战打响，两人都十分担心仍然居住在越南西贡的志民父亲松叔的安危，为了凑足钱将志民父亲接到香港，两人决定帮当地黑帮走私军火到越南......",
                "movie_actor":"周润发,梅艳芳,梁家辉,张可颐,时任三郎,石坚,郑伟伦",
                "movie_name_english":"Ying hung boon sik III: Zik yeung ji gor"
            }
        ],
        "offline_movies":[
            {
                "movie_name":"影子人",
                "movie_id":"10040",
                "delete_time":"2019-05-09 19:18:33"
            }
        ]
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
  1  | online_movies  |  list | 上线内容列表
  1  | update_movies  |  list | 更新内容列表
  1  | offline_movies |  list | 下线内容列表


注：剧 - 季 - 集三者同名字段相互独立无关联，值代表其自身的属性。（如 movie_id 代表剧/季/集在业务系统内的媒资 id）

##### 媒资信息（online_movies/update_movies）:

序号  | 字段名称 |   类型   | 备注
---- | ------- | ------ | -----
  1  | movie_id | int  | 电影id
  2  | movie_title |  string | 电影标题
  3  | movie_name |  string   | 电影名称
  4  | movie_alias |  string | 电影别名
  5  | movie_desc  |  string | 电影描述
  6  | movie_director  |  string | 电影导演
  7  | movie_actor  |  string | 电影主演
  8  | movie_country  |  string | 电影国家地区
  9  | movie_language  |  string | 电影语言
  10 | movie_year  |  string | 电影年份
  11 | movie_type  |  string | 电影类型，1: 电影 2：季播剧
  12 | episode_num  |  string | 集数/季数（movie_type为2是季数）
  13 | vertical_pic  |  string | 竖版海报
  14 | horizontal_pic  |  string | 横版海报
  15 | movie_seasons | list | 如果其是季播剧，则包含该剧的全部季集合
  16 | online_status | string | 媒资上线状态

  ##### 季信息（season）:

序号  | 字段名称 |   类型   | 备注
---- | ------- | ------ | -----
  1  | movie_id | int  | 季的媒资 id
  2  | movie_title | string | 电影标题
  3  | movie_name |   string   | 电影名称
  4  | movie_alias  |   string | 电影别名
  5  | movie_desc  |  string | 电影描述
  6  | movie_director  |  string | 电影导演
  7  | movie_actor  |  string | 电影主演
  8  | movie_country  |  string | 电影国家地区
  9  | movie_language  |  string | 电影语言
  10 | movie_year  |  string | 电影年份
  11 | movie_type  |  string | 电影类型1: 电影 2：季播剧
  12 | total_parts  |   int | 当季的总集数
  13 | season_parts | list | 当季全集


  ##### 集信息（part）:

序号  | 字段名称 |   类型   | 备注
---- | ------- | ------ | -----
  1  | movie_id | int  | 集的媒资 id
  2  | movie_number | string | 当前的集数
  
  
  
##### 下线媒资信息（offline_movies）:

序号  | 字段名称 |   类型   | 备注
---- | ------- | ------ | -----
  1  | movie_id | int  | 电影id
  2  | movie_name |  string | 电影名称
  3  | delete_time | string | 下线时间
     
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