# 读取所有合作伙伴
## 请求地址
```
GET /cms/findPartnerAll?onlyShow=true
```
## 请求样例
```
GET /api/cms/findPartnerAll?onlyShow=true HTTP/1.1
Host: eulerform.net
Cache-Control: no-cache
```
## 请求参数说明
|字段名|数据类型|字段说明|是否必填|默认值|
|---|---|---|---|---|
|onlyShow|boolean|是否仅读取需要显示在首页的伙伴|选填|false|
## 响应内容
```
{
    "statusCode": 200,
    "statusInfo": "OK",
    "data": [
        {
            "id": "c408e202-8f2b-494f-b8b7-798eacf1906e",
            "name": "东方航空",
            "summary": "东方航空公司",
            "logoFileName": "20160827224858-f15ee92e-cab7-4c00-be9c-38afd1d1b7cd.jpg",
            "order": 1,
            "url": "http://www.ceair.com/",
            "show": true
        },
        {
            "id": "591ac6c2-d181-4bc3-b660-b5f78acec4d5",
            "name": "深圳航空",
            "summary": "深圳航空",
            "logoFileName": "20160827224817-7df774e9-150a-4252-ad7a-a973d6f030c0.jpg",
            "order": 2,
            "url": "http://www.shenzhenair.com/",
            "show": true
        },
        {
            "id": "769f5c7d-7574-43b7-839e-4c5cec466086",
            "name": "汉莎航空",
            "logoFileName": "20160828010130-f8853eed-d178-42f5-8b57-ee84ba3808f6.jpg",
            "order": 3,
            "url": "http://www.lufthansa.com/",
            "show": true
        }
    ],
    "dataSize": 3,
    "returnDate": 1472318574939
}
```
## 响应字段说明
|字段名|数据类型|字段说明|
|---|---|---|
|id|UUID|公司ID|
|name|string|公司名称|
|logoFileName|string|LOGO文件名|
|order|int|显示顺序|
|url|string|公司网址|
|summary|string|简介|
|show|boolean|是否在主页显示|