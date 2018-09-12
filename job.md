# 获取公司职位
get /company/:id/job
## request
|名称|类型|说明|
|-----|-----|-----|
## respond
|名称|类型|说明|
|-----|-----|-----|
|success|String|是否成功|
|msg|String|消息|
## 正确示例
![](https://ws1.sinaimg.cn/large/0078urnGly1fv6ujbb3kzj30l80kw405.jpg)
## 错误示例


# 创建职位
post /company/:id/job
## request
|名称|类型|说明|
|-----|-----|-----|
|name|String|职位名称|
|add|String|职位附加|
|amount|String|职位数量|
|salaryMin|String|工资下限|
|salaryMax|String|工资上限|
|jobInfo|String|职位信息|
|location|String|位置|
## respond
|名称|类型|说明|
|-----|-----|-----|
|success|String|是否成功|
|msg|String|消息|
## 正确示例
![](https://ws1.sinaimg.cn/large/0078urnGly1fv6u8dr6olj30ke0fx75c.jpg)
## 错误示例

# 修改职位
put /company/:id/job
## request
|名称|类型|说明|
|-----|-----|-----|
|id|String|职位id|
|name|String|职位名称|
|add|String|职位附加|
|amount|String|职位数量|
|salaryMin|String|工资下限|
|salaryMax|String|工资上限|
|jobInfo|String|职位信息|
|location|String|位置|
## respond
|名称|类型|说明|
|-----|-----|-----|
|success|String|是否成功|
|msg|String|消息|
## 正确示例
![](https://ws1.sinaimg.cn/large/0078urnGly1fv6ubz37cmj30kr0fkt9u.jpg)
## 错误示例

# 删除职位
del /company/:id/job/:jobId
## request
|名称|类型|说明|
|-----|-----|-----|
## respond
|名称|类型|说明|
|-----|-----|-----|
|success|String|是否成功|
|msg|String|消息|
## 正确示例
![](https://ws1.sinaimg.cn/large/0078urnGly1fv6ufu65bdj30of07pt94.jpg)
## 错误示例