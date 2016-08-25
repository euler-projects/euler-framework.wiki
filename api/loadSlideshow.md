# 首页大图获取
## 请求地址
```
GET /cms/loadSlideshow
```
## 请求样例
```
GET /cms/loadSlideshow HTTP/1.1
Host: eulerform.net
Cache-Control: no-cache
```
## 响应内容
```
{
    "data": [
        {
            "id": "496c39c5-57ca-4bdb-b8c6-4062ad65e0f0",
            "imgFileName": "20160824222724-ce3834af-a6ce-4a37-9557-dbfd9a2c7e29.jpg",
            "url": "https://www.baidu.com",
            "order": 0
        },
        {
            "id": "c2e1ad84-a0ed-4184-b51c-b013a2e5d51f",
            "imgFileName": "20160824223704-1811607b-d928-443a-98ce-ef26f80f59a8.jpg",
            "url": "/xxx/xxx",
            "order": 1
        },
        {
            "id": "71adce86-6647-4bd0-9078-1fa8a144f078",
            "imgFileName": "20160824222107-21abebf8-44c1-4490-b175-8e8ea76d73d7.jpg",
            "url": "/xxx/xxx",
            "order": 2
        },
        {
            "id": "11486c14-e0cb-4db2-a1f1-cc91eeeaa6b1",
            "imgFileName": "20160824232211-1444038c-279b-41e2-a566-a094b647eeef.jpg",
            "url": "/xxx/xxx",
            "order": 3
        }
    ]
}
```
## 响应字段说明
|字段名|字段说明|
|---|---|
|id|大图ID|
|imgFileName|大图文件名,不含文件存储目录,请调用系统基本参数接口获取文件存储目录|
|url|大图链接|
|order|显示顺序|
