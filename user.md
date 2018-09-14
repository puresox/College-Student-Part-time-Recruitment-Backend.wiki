# 获取用户信息
get /user
## request
|名称|类型|说明|
|-----|-----|-----|
## respond
|名称|类型|说明|
|-----|-----|-----|
|success|String|是否成功|
|msg|String|消息|
## 正确示例
![](https://ws1.sinaimg.cn/large/0078urnGly1fv3knsbpi7j30mc0k5abi.jpg)
## 错误示例

# 获取用户公司
get /user/company
## request
|名称|类型|说明|
|-----|-----|-----|
## respond
|名称|类型|说明|
|-----|-----|-----|
|success|String|是否成功|
|msg|String|消息|
## 正确示例
![](https://ws1.sinaimg.cn/large/0078urnGly1fv6swphx2mj30q00k33zw.jpg)
## 错误示例

# 获取用户申请记录
get /user/application
## request
|名称|类型|说明|
|-----|-----|-----|
## respond
|名称|类型|说明|
|-----|-----|-----|
|success|String|是否成功|
|msg|String|消息|
## 正确示例
![](https://ws1.sinaimg.cn/large/0078urnGly1fv8ufu0g15j30hg0i7dh1.jpg)
## 错误示例


# 填写用户信息
post /user
## request
|名称|类型|说明|
|-----|-----|-----|
|phone|String|电话|
|name|String|姓名|
|sex|String|性别|
|college|String|大学|
|specialty|String|专业|
|graduationTime|Date|毕业时间|
|birthday|Date|生日|
|email|String|邮箱|
## respond
|名称|类型|说明|
|-----|-----|-----|
|success|String|是否成功|
|msg|String|消息|
## 正确示例
![](https://ws1.sinaimg.cn/large/0078urnGly1fv3kbw45obj30ov0iemye.jpg)
## 错误示例

# 设置用户头像
post /user/img
## request
|名称|类型|说明|
|-----|-----|-----|
|img|String|头像|
## respond
|名称|类型|说明|
|-----|-----|-----|
|success|String|是否成功|
|msg|String|消息|
## 正确示例
![](https://ws1.sinaimg.cn/large/0078urnGly1fv3kkjk68tj30oj0h60tk.jpg)
## 错误示例
