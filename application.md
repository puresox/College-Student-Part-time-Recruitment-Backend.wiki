# 获取公司职位的申请
get /company/:id/job/:jobId
## request
|名称|类型|说明|
|-----|-----|-----|
## respond
|名称|类型|说明|
|-----|-----|-----|
|success|String|是否成功|
|msg|String|消息|

status：0：待审核 1：通过 2：拒绝
## 正确示例
![](https://ws1.sinaimg.cn/large/0078urnGly1fv8ulygmesj30nq0hz3zy.jpg)
## 错误示例


# 拒绝或接受申请
post /company/:id/job/:jobId/application
## request
|名称|类型|说明|
|-----|-----|-----|
|applicationId|String|申请id|
|status|String|申请状态 1：通过 2：拒绝|
## respond
|名称|类型|说明|
|-----|-----|-----|
|success|String|是否成功|
|msg|String|消息|
## 正确示例
![](https://ws1.sinaimg.cn/large/0078urnGly1fv8uqysg6xj30pc0fujse.jpg)
## 错误示例