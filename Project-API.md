#前后端交互接口
---

##一、用户

####1. 登录

接口地址：/api/user/login/common

Request:

Field|Type|Description
-----|----|----
phone|String|用户手机号
password|String|用户密码（SSH明文）


	userLogin = {
        phone: "15012341234",
        password: "bbbbfe321"
    };

Response:


ErrNo|message
-----|------
0|无错误（返回token）
1|用户名或密码错误
100|缺少字段：phone
101|缺少字段：password
200|请输入11位手机号
201|密码长度为6-30位


---
####2. 注册

接口地址：/api/user/register

Request:

Field|Type|Description
-----|---|----
phone|String|用户手机号
password|String|用户密码（SSH明文）
username|String|用户名

	userRegister = {
        phone: "15012341234",
        password: "bbbbfe321",
        username: "lfs"
    };

Response:

ErrNo|message
-----|------
0|无错误
1|手机号已被注册
100|缺少phone字段
101|缺少username字段
102|缺少password字段
200|请输入11位手机号
201|用户名长度为1-30字符
202|密码长度为6-30位

---
以下不可靠

####3. 好友

接口地址: 

添加好友： /api/user/friend/add

删除好友： /api/user/friend/remove

接受好友申请： /api/user/friend/accept

拒绝好友申请： /api/user/friend/reject

Request: （四个都相同）

Field|Type|Description
-----|---|----
token|String|当前用户token
target_user|int|目标用户id


	friend = {
        token: "fdsf",
        target_user: 233
    };
    
Response: 

添加好友:

ErrNo|message
-----|------
0|申请成功
1|token错误
2|目标用户不存在
3|对方已经是你的好友

删除好友： 

ErrNo|message
-----|------
0|删除成功
1|token错误
2|目标用户不存在
3|对方不是你的好友

接受好友请求：

ErrNo|message
-----|------
0|删除成功
1|token错误
2|目标用户不存在
3|对方不曾发出好友申请

拒绝好友请求： 

ErrNo|message
-----|------
0|删除成功
1|token错误
2|目标用户不存在
3|对方不曾发出好友申请

---

##二、照片上传

接口地址：/api/image/upload

Field|Type|Description
-----|---|----
type|String|文件类型
data|String(Base64)|照片数据


	image = {
        type: "png",
        data: "c7zwebr32BDSAxV67THGyguB6t5YgF36erDfgC2GH......."
    };
    
Response:

Field|Type|Description
-----|---|----
url|String|照片url
error|Error|error message

	response = {
		url: "...",
		error: {
			ErrNo: 0,
			message: "success"
		}
	}

---
##三、活动

####1. 活动发布

接口地址：

Request:

Field|Type|Description
-----|---|----
title|String|活动标题
description|String|活动描述
token|String|活动发起者token
invites|String(phone) Array|邀请的好友



time|IOSString|活动时间
images|<a herf="#fileUpload">Url</a> Array|活动图片


location|<a herf="LT">Location Type</a>|活动地点

<div id="LT">Location Type: </div>

* String: Text Descripsion
* Double: Latitude
* Double: Longitude

Respond: 

ErrNo| message
-----|------
0|无错误
1|活动标题不能为空
2|活动时间不能为空
3|活动地点文字描述不能为空
4|活动地点坐标不能为空
5|邀请的好友不能为空
233|其他错误（返回文字描述）

---
<div id="fileUpload">上传图片</div>


