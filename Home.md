## 列表
### [数据库表](#数据库表)
### 接口
1.[接口101-用户注册](#用户注册接口) <br/>
2.[接口102-发验证码](#发验证码接口)<br/>
3.[接口103-用户登录](#用户登录接口)<br/>
4.[接口201-房间列表获取](#房间列表获取接口)<br/>

### server: http://tommyyang.cn:8090/GiftRoom

### 数据库表<span id='#数据库表'></span>

```
USE `giftroom`;

CREATE TABLE `users` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(45) NULL COMMENT '用户名 注册后不可修改 唯一',
  `nickname` varchar(45) NOT NULL COMMENT '昵称 可修改',
  `realname` varchar(45) NULL DEFAULT '' COMMENT '姓名',
  `password` varchar(45) NOT NULL DEFAULT '' COMMENT '密码',
  `gender` varchar(10) NULL COMMENT '性别',
  `telnumber` varchar(12) NOT NULL COMMENT '手机号',
  `user_type` int(11) NOT NULL DEFAULT 1 COMMENT '用户类型 1-普通会员 2-vip', 
  `user_status` int(11) NOT NULL DEFAULT 1 COMMENT '用户状态 0-注销 1-正常', 
  `reg_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '注册时间',
  `modify_time` timestamp NOT NULL DEFAULT '2017-10-21 00:00:00' COMMENT '修改时间',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=26 DEFAULT CHARSET=utf8 COMMENT '用户表';

CREATE TABLE `rooms` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `num` varchar(45) NOT NULL COMMENT '房间号-唯一',
  `name` varchar(45) NOT NULL COMMENT '房间名',
  `url` varchar(45) NOT NULL DEFAULT '' COMMENT '房间路径',
  `picture` varchar(45) NOT NULL DEFAULT '' COMMENT '房间图像路径',
  `onlinenum` INTEGER NOT NULL DEFAULT 0 COMMENT '房间在线人数',
  `status` int(11) NOT NULL DEFAULT 1 COMMENT '房间状态 0-删除 1-正常',
  `c1` varchar(12) NULL COMMENT '扩展1',
  `c2` int(11) NULL COMMENT '扩展2',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=26 DEFAULT CHARSET=utf8 COMMENT '房间表';

```

### 用户注册接口<span id='#用户注册接口'></span>
### 接口:/userapi/user/reg/{telnumber}.do   
    Method: Post

#### 参数
参数名称|参数类型|是否必须参数|描述
:----:|:-----:|:-----:|:-----:
nickname|string|是|用户昵称
password|string|是|用户密码
telnumber|string|是|手机号
msgId|string|是|发验证码接口返回的短信id
code|string|是|验证码
#### 返回结果
参数名称|参数类型|是否必须参数|描述
:----:|:-----:|:-----:|:-----:
code|int|是|1001-sever error,2001-smscode error,3001-telnumber exist,0-success

#### 返回例子
```
{
    code: 0,
    data: {
        id: 26,
        name: null,
        nickname: "tommy",
        realName: "",
        password: "123456",
        gender: null,
        telnumber: "18365103567",
        userType: null,
        userStataus: null,
        regTime: null,
        modifyTime: null
    },
    message: "success",
    ts: 1508661994198
}
```

### 发验证码接口<span id='#发验证码接口'></span>
### 接口:/userapi/user/smscode/send/{telnumber}.do

#### 参数
参数名称|参数类型|是否必须参数|描述
:----:|:-----:|:-----:|:-----:
telnumber|string|是|手机号

#### 返回结果
参数名称|参数类型|是否必须参数|描述
:----:|:-----:|:-----:|:-----:
msgId|string|是|短信Id,验证时需要回传
code|int|是|1001-sever error,2001-smscode error,3001-telnumber exist,0-success

#### 返回例子
```
{
    code: 0,
    data: {
        msgId: "356346537323"
    },
    message: "success",
    ts: 1508663708696
}
```

### 用户登录接口<span id='#用户登录接口'></span>
### 接口:/userapi/user/login/{telnumber}.do

#### 参数
参数名称|参数类型|是否必须参数|描述
:----:|:-----:|:-----:|:-----:
password|string|是|用户密码
telnumber|string|是|手机号

#### 返回结果
参数名称|参数类型|是否必须参数|描述
:----:|:-----:|:-----:|:-----:
code|int|是|1001-sever error,2001-smscode error,3001-telnumber exist,0-success

#### 返回例子
```
{
    code: 0,
    data: {
        id: 26,
        name: null,
        nickname: "tommy",
        realName: "",
        password: "123456",
        gender: null,
        telnumber: "18365103567",
        userType: null,
        userStataus: null,
        regTime: null,
        modifyTime: null
    },
    message: "success",
    ts: 1508661994198
}
```

### 房间列表获取接口<span id='#房间列表获取接口'></span>
### 接口:/roomapi/room/getall.do

#### 参数
参数名称|参数类型|是否必须参数|描述
:----:|:-----:|:-----:|:-----:

#### 返回结果
参数名称|参数类型|是否必须参数|描述
:----:|:-----:|:-----:|:-----:
code|int|是|1001-sever error,2001-smscode error,3001-telnumber exist,0-success

#### 返回例子

```
{
code: 0,
data: [
{
id: 1,
num: "10001",
name: "测试房间1",
picture: "",
onlinenum: "0",
status: 1
},
{
id: 2,
num: "10002",
name: "测试房间2",
picture: "",
onlinenum: "0",
status: 1
},
{
id: 3,
num: "10003",
name: "测试房间3",
picture: "",
onlinenum: "0",
status: 1
},
{
id: 4,
num: "10004",
name: "测试房间4",
picture: "",
onlinenum: "0",
status: 1
},
{
id: 5,
num: "10005",
name: "测试房间5",
picture: "",
onlinenum: "0",
status: 1
}
],
message: "success",
ts: 1510996423142
}

```