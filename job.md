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

# 获取默认10个兼职
get /job/default
## request
|名称|类型|说明|
|-----|-----|-----|
## respond
|名称|类型|说明|
|-----|-----|-----|
|success|String|是否成功|
|msg|String|消息|
## 正确示例
![](https://ws1.sinaimg.cn/large/0078urnGly1fv8toixrj4j30k80l8jsx.jpg)
## 错误示例

# 搜索兼职
post /job/search
## request
|名称|类型|说明|
|-----|-----|-----|
|keyword|String|关键词|
## respond
|名称|类型|说明|
|-----|-----|-----|
|success|String|是否成功|
|msg|String|消息|
## 正确示例
![](https://ws1.sinaimg.cn/large/0078urnGly1fv8trjm31wj30ln0mc3zw.jpg)
## 错误示例

# 申请兼职
post /job/application
## request
|名称|类型|说明|
|-----|-----|-----|
|jobId|String|申请的职位id|
|resumeId|String|所用简历的id|
## respond
|名称|类型|说明|
|-----|-----|-----|
|success|String|是否成功|
|msg|String|消息|
## 正确示例
![](https://ws1.sinaimg.cn/large/0078urnGly1fv8u6a35y0j30lh0fkdgp.jpg)
## 错误示例
