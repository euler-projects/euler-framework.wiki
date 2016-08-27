# 读取首页大图
## 请求地址
```
GET /cms/findSlideshowAll
```
## 请求样例
```
GET /api/cms/findSlideshowAll HTTP/1.1
Host: eulerform.net
Cache-Control: no-cache
```
## 请求参数说明
|字段名|数据类型|字段说明|是否必填|默认值|
## 响应内容
```
{
  "data": [
    {
      "id": "e42b6e17-bb5c-4a55-bf42-3d896eaff806",
      "imgFileName": "20160827222559-39e05622-d78c-4639-8b08-096690da6da6.jpg",
      "url": "http://www.baidu.com",
      "order": 0
    },
    {
      "id": "10648c9d-c126-4a4d-be32-1b84b98fb01e",
      "imgFileName": "20160827222559-c6aa7f12-6437-48bc-adc4-c64aad4b3d51.jpg",
      "url": "http://www.sina.com.cn",
      "order": 1
    },
    {
      "id": "e708d27e-82d0-47f3-995b-592ea40e7536",
      "imgFileName": "20160827222559-8f9257bc-f70e-4ea8-8d07-41359b6fc3f2.jpg",
      "url": "http://github.com",
      "order": 2
    },
    {
      "id": "e41e77ba-01eb-45dc-91c0-34b2a0ccad9d",
      "imgFileName": "20160827222559-e292c249-70b1-4fd5-8861-fcdb1800ba68.jpg",
      "url": "http://qq.com",
      "order": 3
    }
  ]
}
```
## 响应字段说明
|字段名|数据类型|字段说明|
|---|---|---|
|id|UUID|大图ID|
|imgFileName|string|大图文件名|
|url|string|大图链接|
|order|int|显示顺序|