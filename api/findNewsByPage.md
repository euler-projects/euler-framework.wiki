# 分页读取新闻
## 请求地址
```
GET /api/cms/findNewsByPage?pageIndex=1&pageSize=10&loadText=true&enableTop=true
```
## 请求样例
```
GET /api/cms/findNewsByPage?pageIndex=1&amp;pageSize=10&amp;loadText=true&amp;enableTop=true HTTP/1.1
Host: eulerform.net
Cache-Control: no-cache
```
## 请求参数说明
|字段名|数据类型|字段说明|是否必填|默认值|
|---|---|---|---|---|
|pageIndex|int|页码|必填|无|
|pageSize|int|每页记录数|必填|无|
|loadText|boolean|是否读取正文|选填|false|
|enableTop|boolean|置顶新闻是否排在返回列表的最前端|必填|false|
## 响应内容
```
{
    "statusCode": 200,
    "statusInfo": "OK",
    "data": [
        {
            "id": "940520ea-105e-4697-837f-d19c3dd3043e",
            "title": "第一篇新闻",
            "author": "测试人",
            "top": true,
            "summary": "第一篇新闻第一篇新闻第一篇新闻第一篇新闻第一篇新闻第一篇新闻第一篇新闻",
            "pubDate": 1472221224000,
            "imageFileName": "20160826222202-e9b9a631-cda6-49e5-8b81-2f866d42df76.jpg",
            "text": "<p>哈哈哈</p><p><img src=\"/lehang/upload/ueditor/images/2016-08-26/20160826222102-d8c1185c-6ec7-4937-82df-c0e421457b7f.jpg\" title=\"20160826222102-d8c1185c-6ec7-4937-82df-c0e421457b7f.jpg\" alt=\"a745ff3a611d6f12cdb36eba0d792b3a.jpg\"/></p><p><br/></p><p style=\"line-height: 16px;\"><img src=\"http://localhost:8080/lehang/resources/scripts/lib/ueditor/dialogs/attachment/fileTypeImages/icon_jpg.gif\"/><a style=\"font-size:12px; color:#0066cc;\" href=\"/lehang/upload/ueditor/files/2016-08-26/20160826222114-1a34376e-0edc-4add-a9a1-2c3e23c3c4fa.jpg\" title=\"b003d46a34e2f9e036dcb65a2515df54.jpg\">b003d46a34e2f9e036dcb65a2515df54.jpg</a></p><p><br/></p>"
        },
        {
            "id": "ac5016e2-058b-449c-903a-f659f89089cf",
            "title": "第二篇新闻",
            "author": "测试",
            "top": false,
            "summary": "测试图片上传是否成功",
            "pubDate": 1472221634000,
            "imageFileName": "20160826222749-5cbbfc5e-28ae-4eaf-929f-aff6df8e7ec5.jpg",
            "text": "<p>哈哈哈</p>"
        }
    ],
    "dataSize": 2,
    "returnDate": 1472312907610,
    "total": 2,
    "pageIndex": 1,
    "pageSize": 10
}
```
## 响应字段说明
|字段名|数据类型|字段说明|
|---|---|---|
|id|UUID|新闻ID|
|title|string|新闻标题|
|author|string|作者|
|top|boolean|是否置顶|
|summary|string|简介|
|pubDate|timestamp(3)|发表时间|
|imageFileName|string|题图文件名|
|text|text/html|正文|