
包含IM消息和控制消息

[toc]


### 0-1.用户接入客服通知
```java
{
    "type": "entercs",
    "content": "您有新用户接入-100001",
    "from": "528109", // 客户id （对应游云uid或者客服id）
    "to": "56", // 客服id
    "ext_content": { // 对应meta扩展信息，目前按照库拍消息格式，作为用户信息使用
      "name": "大雄",
      "id": "2875049875",
      "pic": "http://wx.qlogo.cn/mmopen/KAJFI"
    },
    "dialog_id":{    //会话id，对应了乐居使用，会话结束添加标识使用
        "wo":"656390-global-656067-1487673803334",  //全局会话标识
        "dialogOrder":"656390-dialog-3-1487673803786"   //局部会话标识
    }
}
```


### 0-2.用户重新接入客服通知
```java
{
    "type": "reentercs",
    "content": "您有用户重新接入-100001",
    "from": "528109", // 客户id （对应游云uid或者客服id）
    "to": "56", // 客服id
    "ext_content": { // 对应meta扩展信息，目前按照库拍消息格式，作为用户信息使用
      "name": "大雄",
      "id": "2875049875",
      "pic": "http://wx.qlogo.cn/mmopen/KAJFI"
    },
    "dialog_id":{    //会话id，对应了乐居使用，会话结束添加标识使用
        "wo":"656390-global-656067-1487673803334",  //全局会话标识
        "dialogOrder":"656390-dialog-3-1487673803786"   //局部会话标识
    }
}
```


### 0-3 用户长时间未发言自动断开
```java
{
    "type": "time_out_user",
    "uid": "650381"
}
```


### 0-4 用户离开客服通知
```java
{
    "type": "leavecs",
    "content": "您有用户断开连接-100001",
    "from": "528109", // 客户id （对应游云uid或者客服id）
    "to": "56", // 客服id
}
```


### 0-5 user-->customer  IM消息对应客户端meta文本消息的格式，content部分就是客户端文本内容和消息类型，参考机器人消息说明
```java
{
    "type": "message",
    "content": {
        "type": "text",
        "content": "是什么材质的？"
    },
    "ext_content": { // 对应meta扩展信息，目前按照库拍消息格式，作为用户信息使用
      "name": "大雄",
      "id": "2875049875",
      "pic": "http://wx.qlogo.cn/mmopen/KAJFI"
    },
    "from": "528109", // 发送者id （对应游云uid或者客服id）
    "to": "56", // 接收者id
    "id": "1234-conv-400.20324982" // 消息id，发送者给消息定义的唯一标示
}
```



### 0-6 user-->customer  IM消息对应客户端meta图片消息的格式，content部分就是图片的地址和消息类型
```java
{
    "type": "message",
    "content": {
        "type": "image",
        "image_thumb":"/9j/4AAQSkZJRgABAgAAAQABAAD/2wBDAAgGBgcGBQgHBwcJ", //缩略图,二进制数据
        "image_url": "http://10.0.8.91:8096/fileProcess/custGetImage?id=524631-532697-5" //原图的请求地址
    },
    "ext_content": { // 对应meta扩展信息，目前按照库拍消息格式，作为用户信息使用
      "name": "大雄",
      "id": "2875049875",
      "pic": "http://wx.qlogo.cn/mmopen/KAJFI"
    },
    "from": "528109", // 发送者id （对应游云uid或者客服id）
    "to": "56", // 接收者id
    "id": "1234-conv-400.20324982" // 消息id，发送者给消息定义的唯一标示
}
```



### 0-7 customer-->user  IM消息对应客户端meta图片消息的格式，content部分就是图片的地址和消息类型
```java
{
    "type": "message",
    "content": {
        "type": "image",
        "fid":"547240-549341-19",
        "file_length_byte":216177
    },
    "ext_content": { // 对应meta扩展信息，目前按照库拍消息格式，作为用户信息使用
      "name": "大雄",
      "id": "2875049875",
      "pic": "http://wx.qlogo.cn/mmopen/KAJFI"
    },
    "from": "528109", // 发送者id （对应游云uid或者客服id）
    "to": "56", // 接收者id
}
```


- 1.客服转移
```java
{
  "type": "transfer",
  "content": {
    "type": "text",
    "content": "客户账户问题帮助解答" // 转移的提示信息
  },
  "origin": "528109", // 客户uid
  "from": "54", // 请求转移客服id
  "to": "56", // 转入的客服id
  "id": "1",
  "session": "cs-1",
  "mode": "auto", // auto|manual 代表接受转移方式
  "reason": "机器人转人工"
}
```
 
- 2.转移应答，对应auto模式，应该自动返回应答不需要客服人员干预
```java
{
  "type": "transfer_ack",
  "code": 200 // 200|486代表请求是否应答 
  "origin": "528109",
  "from": "54",
  "to": "56",
  "id": "1",
  "session": "cs-1",
}
```


### 1.1、获取客服当前连接的用户
- 请求数据
```java
{
    "type": "user_list",
    "customer_id": "528109" // 客服id 
}
```
- 返回结果
```java
{
    "type": "user_list",
    "users": ["1234","3456","2345"],    //客服当前连接的用户列表
    "customer_id": "528109" // 客服id 
}
```

### 1.2、踢除客服当前连接的客户
- 请求数据
```java
{
    "type": "kill_user",
    "customer_id": "528109",    //客服id
    "uid": "1234"
}
```
- 返回结果
```java
{
    "type": "kill_user",
    "uid": “1234”,    //踢除成功的用户
    "success": true // 踢除结果 
}
```


### 1.3、客服离开/挂起
- 请求数据
```java
{
    "type": "leavecs",
    "customer_id": "528109" // 客服id
}
```
- 返回结果
```java
{
    "type": "leavecs",
    "customer_id": “528109”,    //客服id
    "success": true // 离开结果
}
```

### 1.4、客服进入/取消挂起
- 请求数据
```java
{
    "type": "online",
    "customer_id": "528109", // 客服id
    "group_id": 1    //客服组id
}
```
- 返回结果
```java
{
    "type": "online",
    "customer_id": “528109”,    //客服id
    "success": true // 进入结果
}
```

### 1.5、customer 客服离线/登出向websocket发送离开的消息
- 请求数据
```java
{
    "type": "off_line",
    "customer_id": "528109" // 客服id
}
```


### 1.6、websocket 客户端发送心跳消息
- 请求数据
```java
{
    "type": "heartBeat",
    "customer_id": "528109", // 客服id
    "message": "1" // 心跳消息
}
```
- 返回数据
```java
{
    "type": "heartBeat",
    "customer_id": "528109", // 客服id
    "success": true // 心跳消息
}
```


### 1.7、websocket 设置客服接待用户最大数量
- 请求数据
```java
{
    "type": "set_max_conn_user_count",
    "customer_id": "528109", // 客服id
    "max_conn_count": "15" // 客服接待用户最大数
}
```
- 返回数据
```java
{
    "type": "set_max_conn_user_count",
    "customer_id": "528109", // 客服id
    "success": true 
}
```


### 2.1、客服登录获取token
- 请求地址  
http://10.0.8.91:8096/customer/login
- 请求类型  
  GET
- 请求参数  
phone_number  手机号  
password 密码  

- 返回结果
```java
{
    "result": {
        "group_id": 30000,
        "name": "mina",
        "customer_id": "21000",
        "token": "b00628e94008b05b1a2700eb4356e93a38d3a055db759e757e2061ecf95024f1c6a8a08e6dce7d021e936b76071ad2fdfc9df2e91f35dd0e75197144ea452d0b7e7e39271f2416c4f26d9da2cabfeff1"
    },
    "api_status": 1   //0.失败，1.成功
}
```
### 2.2、客服登录websocket
- 请求地址  
ws://10.0.8.91:8097/websocket?data=eyJ0b2tlbiI6ImNmNGZkODg4YjUyOGU3OTMzMzJkYzIxMzU0ZTg5MmViMzJhMDVlYTdlMzQ4ZmI2ZWY5MmNiMmE0ZDI1ODkxOWYiLCJyb29tX2lkIjoxNTM5MjEsInNhbGVfaWQiOjE0NzQ1OTk2MzV9
- 请求参数描述  
data 请求数据，生成方式
乐居(
{
    "customer_id": "210000",
    "token": "xxx",
    "groups": [
        {
            "group_id:": "1111",
            "group_name": "北京",
            "level": 2
        },
        {
            "group_id:": "0000",
            "group_name": "全国",
            "level": 1
        }
    ]
})、
库拍({
    "group_id": "111111",
    "customer_id": "210000",
    "token": "xxx"})
,将此数据base64加密
 

- 连接成功的结果  
  根据websocket对象判断是否连接成功

### 2.3、客服发送文件
- 请求地址  
http://10.0.8.91:8096/fileProcess/custUploadFile
- 请求参数  
from  发送者  
to 接收者  
fid 文件id from-to-date(毫秒)
fileUpload 文件名称  

- 返回结果
```java
{
    "result": {
        "fid": "20001-524631-1483932209913",
        "success": true,
        "filePath": "http://localhost:8096/fileProcess/custGetImage?id=20001-524631-1483932209913",
        "fileLengthByte": 216177,   //文件大小，用于在发送文件消息时传给客服用于发送给客户端
        "secess": true,
        "thumbFilePath": "http://localhost:8096/fileProcess/custGetImageThumb?id=20001-524631-1483932209913"
    }
}
```



### 2.4、获取用户信息(订单 or 用户详情)
- 请求地址  
http://10.0.8.91:8096/customer/user_info/show
- 请求类型  
  GET
- 请求参数  
uid  当前客户的uid(游云的uid)  
json_callback   

- 返回结果
```java
{
    "result": {
        "data": {
            "nick": "Q爱NI",
            "prvalue": 7,
            "uid": 4046832841875102,
            "phoneNum": "15812345678",
            "dealCount": 10,
            "schoolCount": 10
        },
        "type": "1"
    },
    "api_status": 1
}
```

### 2.5、获取所有标签

url：/tag/getAll

请求方式：GET

请求参数：无

请求返回：

```json
[
	{
		"child":[
			{
				"child":[
					{
						"child":"",
						"hasChild":0,
						"tag":{
							"id":3,
							"level":3,
							"name":"三级标签",
							"parentId":2
						}
					}
				],
				"hasChild":1,
				"tag":{
					"id":2,
					"level":2,
					"name":"二级标签",
					"parentId":1
				}
			}
		],
		"hasChild":1,
		"tag":{
			"id":1,
			"level":1,
			"name":"一级标签",
			"parentId":0
		}
	}
]
```

### 2.6、新增标签

url：/tag/save

请求方式：GET

请求参数：

名称 | 必选 | 类型 | 默认值 | 说明
---|---|---|---|---|---
name | true | string | none | 标签名称
level | true | int | none | 标签级别
parent_id | false | string | 0 | 标签父id

请求返回：

```json
{
	"id":7,
	"level":2,
	"name":"二级测试标签",
	"parentId":1
}
```

### 2.7、更新标签

url：/tag/update

请求方式：GET

请求参数：

名称 | 必选 | 类型 | 默认值 | 说明
---|---|---|---|---|---
name | true | string | none | 标签名称
id | true | long | none | 标签id

请求返回：

```json
{
	"id":7,
	"level":2,
	"name":"二级测试标签",
	"parentId":1
}
```

### 2.8、删除标签,会同时删除所有子标签

url：/tag/delete

请求方式：GET

请求参数：

名称 | 必选 | 类型 | 默认值 | 说明
---|---|---|---|---|---
id | true | long | none | 标签id

请求返回：

```json
true
```