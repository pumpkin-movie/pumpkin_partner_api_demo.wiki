## 1. 整体流程
![](https://github.com/pumpkin-movie/pumpkin_partner_api_demo/blob/master/doc/CDN%20UAC-20180930.jpg?raw=true)

## 2. 参数内容
+ remote_addr,CDN获取到的客户访问的IP地址，一般不会为null值
+ uri，请求的uri地址，包含地址中"?"后的全部内容，如: http://cdn.vcinema.com/2019/test.mp4?auth=xxxxx ,则uri=/2019/test.mp4?auth=xxxxx，一般不会为null值
+ http_via，请求服务经过的代理服务器的信息，大多数情况下是null值
+ http_x_forwarded_for，是用来识别通过HTTP代理或负载均衡方式连接到Web服务器的客户端最原始的IP地址的HTTP请求头字段，大多数情况下不会为null值。  _**参考资料**：_[X-Forwarded-For](https://zh.wikipedia.org/wiki/X-Forwarded-For)
+ http_referer,标准的http协议中的referer信息，可能为null。  _**参考资料：**_[HTTP_REFERER](https://zh.wikipedia.org/wiki/HTTP參照位址)
+ http_user_agent，浏览器的身份标识字符串, 一般不会为null。  _**参考资料**_ [HTTP_USER_AGENT](https://zh.wikipedia.org/wiki/用户代理)

## 3. 返回值内容
+ Status 403，鉴权失败，拒绝用户访问
+ Status 401，鉴权失败，但是返回用户的Status=200，同时UAC服务会通过Response Header中的location传递一个用户访问的url，给用户响应这个服务地址
+ Status 200，鉴权成功，用户直接访问（如无法调用到uac服务，或者服务无响应，为默认返回值）

## 4. 使用代理伺服器 Proxy 的情況
使用代理伺服器的情況下，HTTP Header 會有不同的行為。例如 Elite Proxy 如何隱藏客戶端的真實 IP。以下簡單介紹幾種常見的狀況給各位參考。

### 4.1 直接連線 （沒有使用 Proxy）
- REMOTE_ADDR: 客戶端真實 IP
- HTTP_VIA: 無
- HTTP_X_FORWARDED_FOR: 無

### 4.2 Transparent Proxy
- REMOTE_ADDR: 最後一個代理伺服器 IP
- HTTP_VIA: 代理伺服器 IP
- HTTP_X_FORWARDED_FOR: 客戶端真實 IP，後以逗點串接多個經過的代理伺服器 IP

### 4.3 Anonymous Proxy
- REMOTE_ADDR: 最後一個代理伺服器 IP 
- HTTP_VIA: 代理伺服器 IP
- HTTP_X_FORWARDED_FOR: 代理伺服器 IP，後以逗點串接多個經過的代理伺服器 IP

### 4.4 High Anonymity Proxy (Elite Proxy)
- REMOTE_ADDR: 代理伺服器 IP
- HTTP_VIA: 無
- HTTP_X_FORWARDED_FOR: 無 (或以逗點串接多個經過的代理伺服器 IP)