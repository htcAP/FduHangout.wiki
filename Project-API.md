#前后端交互接口
---

##一、登录、注册

####1. 用户名密码登录

接口地址：/api/user/login/common

Request:

Field|Type|Description
-----|----|----
phone|String|用户手机号
password|String|用户密码（SSH明文）

e.g. {"phone": "15012345678", "password": "tianqibucuo"}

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

####2. Token登录验证

接口地址：/api/user/login/token

Request:

Field|Type|Description
-----|----|----
token|String|用户token

Response: 

ErrNo|message
-----|------
0|无错误
1|token错误，请重新登录
100|缺少token字段

---
####3. 注册

接口地址：/api/user/register

Request:

Field|Type|Description
-----|---|----
phone|String|用户手机号
password|String|用户密码（SSH明文）
username|String|用户名

e.g. {"phone": "15012345678", "password": "tianqibucuo"， “username”: "lfs"}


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

---
##二、活动

####1. 活动发布

接口地址：

Request:

Field|Type|Description
-----|---|----
title|String|活动标题
description|String|活动描述
founder|String|活动发起者
time|IOSString|活动时间
location|<a herf="LT">Location Type</a>|活动地点
invites|String(phone) Array|邀请的好友
images|<a herf="#fileUpload">Url</a> Array|活动图片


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


