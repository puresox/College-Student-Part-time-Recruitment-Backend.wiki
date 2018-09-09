# 获取用户信息
get /resume
## request
|名称|类型|说明|
|-----|-----|-----|
## respond
|名称|类型|说明|
|-----|-----|-----|
|success|String|是否成功|
|msg|String|消息|
## 正确示例
![](https://ws1.sinaimg.cn/large/0078urnGly1fv3lepmpx7j30m60mcq4m.jpg)
## 错误示例


# 创建简历
post /resume
## request
|名称|类型|说明|
|-----|-----|-----|
|phone|String|电话|
|name|String|姓名|
|sex|String|性别|
|college|String|大学|
|specialty|String|专业|
|birthday|Date|生日|
|email|String|邮箱|
|img|String|头像|
## respond
|名称|类型|说明|
|-----|-----|-----|
|success|String|是否成功|
|msg|String|消息|
## 正确示例
![](https://ws1.sinaimg.cn/large/0078urnGly1fv3lauwqslj30mv0h1t9t.jpg)
## 错误示例

# 修改简历
put /resume
## request
|名称|类型|说明|
|-----|-----|-----|
|id|String|简历id|
|phone|String|电话|
|name|String|姓名|
|sex|String|性别|
|college|String|大学|
|specialty|String|专业|
|birthday|Date|生日|
|email|String|邮箱|
|img|String|头像|
## respond
|名称|类型|说明|
|-----|-----|-----|
|success|String|是否成功|
|msg|String|消息|
## 正确示例
![](https://ws1.sinaimg.cn/large/0078urnGly1fv3lm82qxfj30kk0hkwfm.jpg)
## 错误示例
