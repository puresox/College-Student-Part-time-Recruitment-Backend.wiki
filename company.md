# 获取公司信息
get /company/:id
## request
|名称|类型|说明|
|-----|-----|-----|
## respond
|名称|类型|说明|
|-----|-----|-----|
|success|String|是否成功|
|msg|String|消息|
## 正确示例
![](https://ws1.sinaimg.cn/large/0078urnGly1fv6srvzou7j30lz0gfab7.jpg)
## 错误示例


# 创建公司
post /company
## request
|名称|类型|说明|
|-----|-----|-----|
|name|String|公司名称|
|type|String|公司类型|
|introduction|String|公司介绍|
|scope|String|公司规模|
|specialty|String|公司专业|
|city|String|公司城市|
## respond
|名称|类型|说明|
|-----|-----|-----|
|success|String|是否成功|
|msg|String|消息|
## 正确示例
![](https://ws1.sinaimg.cn/large/0078urnGly1fv6sjkmqraj30n20g2757.jpg)
## 错误示例

# 上传商业许可
post /company/businessLicence
## request
|名称|类型|说明|
|-----|-----|-----|
|id|String|公司id|
|businessLicence|String|公司商业许可|
## respond
|名称|类型|说明|
|-----|-----|-----|
|success|String|是否成功|
|msg|String|消息|
## 正确示例
![](https://ws1.sinaimg.cn/large/0078urnGly1fv6sntcfpqj30kk0fjwfc.jpg)
## 错误示例

# 修改公司
put /company
## request
|名称|类型|说明|
|-----|-----|-----|
|id|String|公司id|
|name|String|公司名称|
|type|String|公司类型|
|introduction|String|公司介绍|
|scope|String|公司规模|
|specialty|String|公司专业|
|city|String|公司城市|
## respond
|名称|类型|说明|
|-----|-----|-----|
|success|String|是否成功|
|msg|String|消息|
## 正确示例
![](https://ws1.sinaimg.cn/large/0078urnGly1fv6sqkf05oj30l90g8my4.jpg)
## 错误示例
