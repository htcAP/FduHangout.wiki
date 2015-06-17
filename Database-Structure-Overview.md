#Bussiness Objects

##Users
储存所有用户信息
 >  - id 默认字段，用作用户识别id
 >  - username 用户名
 >  - password 密码哈希字符串
 >  - phone 手机号，用户唯一
 >  - timestamp 该项加入表的时间戳

##Friendships
储存所有好友关系
> - id 默认字段，用作好友信息识别id
> - user_id 好友1用户id
> - friend_id 好友2用户id
> - timestamp 该项加入表的时间戳


##Activities
活动信息
> - id 默认字段，用作活动识别id
> - title 活动标题
> - detail 活动简介
> - join_deadline 加入截止日期
> - organizer 组织者用户id
> - timestamp 该项加入表的时间戳


##ActivityResponses
用户对应的活动请求
> - id 默认字段
> - user_id 用户id
> - activity_id 活动id
> - status 状态，可用[accepted=1] [rejected=-1] [pending=0] 
> - activity_tip 对于活动的建议id
> - timestamp 该项加入表的时间戳

##ActivityTips
活动建议时间、日期、地点
> - id 默认字段，用作用户的活动建议识别id
> - time 建议时间
> - date 建议日期
> - latitude 经度
> - longitude 纬度
> - timestamp 该项加入表的时间戳

##resources
映射图片资源地址
> - id 默认字段，用作图片资源识别id
> - res_type 图片资源所属类别，可用[activity_image=0] [user_protrait=1]
> - res_id 图片资源所属类别对应id
> - url 图片资源url
> - timestamp 该项加入表的时间戳

##user_logs
用户登陆信息
> - id 默认字段
> - user_id 用户id
> - token 用户token，业务中用token标记用户
> - timestamp 用户最近登陆时间戳