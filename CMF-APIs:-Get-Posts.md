* [根据文章ID获取文章][] GET cms/post/{postId}
* [获取发表过某类型文章的所有年份](#获取发表过某类型文章的所有年份) GET cms/post/type/{type}:availableYears
* [按文章类型读取文章](#按文章类型读取文章) GET cms/post/type/{type}?year={year}&top={true|false}&max={max}
* [按文章类型分页读取文章](#按文章类型分页读取文章) GET cms/post/type/{type}:pageMode?pageSize={pageSize}&pageIndex={pageIndex}

## 根据文章ID获取文章

### 接口地址

```
cms/post/{postId}
```

### 接口响应

```json
{
    "id": "7d80d21a-574d-4de1-87e1-298879dff29c",
    "type": "judges",
    "locale": "zh_CN",
    "title": "李德庚",
    "themePictureArchiedFileId": "56567124-576c-4ecc-886f-6200531980da",
    "authorId": "00000000-0000-0000-0000-000000000000",
    "authorUsername": "root",
    "createDate": 1507131670000,
    "updateDate": 1356969600000,
    "content": "<p><span style=\"color: rgb(255, 0, 0); font-size: 36px;\">李德庚</span></p><p><br/></p><p>清华大学副教授<br/></p><p>策展人、设计师</p><p>博物馆及美术馆学术顾问</p><p><br/></p><p><span style=\"font-size: 14px; font-family: arial, helvetica, sans-serif; color: rgb(127, 127, 127);\">曾任清华美院视觉传达设计系副主任</span><br/></p>",
    "order": 0,
    "top": false,
    "approved": true,
    "themePicturePath": "/demo/image/56567124-576c-4ecc-886f-6200531980da"
}
```
|字段名称|字段类型|字段说明|
|---|---|---|
|id|string|文章ID|
|type|string|文章类型|
|locale|string|语言|
|title|string|标题|
|themePictureArchiedFileId|string|题图文件ID|
|themePicturePath|string|题图文件路径|
|authorId|string|作者用户ID|
|authorUsername|string|作者用户名|
|createDate|date|创建时间|
|updateDate|date|发布时间|
|content|html|文章内容|
|order|int|顺序|
|top|boolean|是否置顶|
|approved|boolean|是否审核通过|

## 获取发表过某类型文章的所有年份

### 接口地址

```
GET cms/post/type/{type}:availableYears
```
|参数名称|参数类型|参数说明|是否必填|默认值|
|---|---|---|---|---|
|type|string|文章类型|是|无|

### 接口响应

```json
[
    "2013",
    "2015",
    "2017"
]
```

## 按文章类型读取文章

### 接口地址

```
GET cms/post/type/{type}?year={year}&top={true|false}&max={max}
```

|参数名称|参数类型|参数说明|是否必填|默认值|
|---|---|---|---|---|
|type|string|文章类型|是|无|
|year|string|文章发布年份, yyyy格式, 为空表示不限制年份|否|无|
|top|boolean|只读取置顶文章|否|false|
|max|int|查询结果数量限制，取值范围[1,100]|否|20|

### 接口响应

```json
[
    {
        "id": "7d80d21a-574d-4de1-87e1-298879dff29c",
        "type": "judges",
        "locale": "zh_CN",
        "title": "李德庚",
        "themePictureArchiedFileId": "56567124-576c-4ecc-886f-6200531980da",
        "authorId": "00000000-0000-0000-0000-000000000000",
        "authorUsername": "root",
        "createDate": 1507131670000,
        "updateDate": 1356969600000,
        "order": 0,
        "top": false,
        "approved": true,
        "themePicturePath": "/demo/image/56567124-576c-4ecc-886f-6200531980da"
    },
    {
        "id": "7d80d21a-574d-4de1-87e1-298879dff29e",
        "type": "judges",
        "locale": "zh_CN",
        "title": "李德庚",
        "themePictureArchiedFileId": "56567124-576c-4ecc-886f-6200531980da",
        "authorId": "00000000-0000-0000-0000-000000000000",
        "authorUsername": "root",
        "createDate": 1507131670000,
        "updateDate": 1381678616000,
        "order": 1,
        "top": false,
        "approved": true,
        "themePicturePath": "/demo/image/56567124-576c-4ecc-886f-6200531980da"
    }
]
```
字段说明参考[根据文章ID获取文章][]

## 按文章类型分页读取文章

### 接口地址

```
GET cms/post/type/{type}:pageMode?pageSize={pageSize}&pageIndex={pageIndex}
```

|参数名称|参数类型|参数说明|是否必填|默认值|
|---|---|---|---|---|
|pageSize|int|每页数量|是|无|
|pageIndex|int|页码,从1开始|是|无|

返回字段说明参考[根据文章ID获取文章][]

[根据文章ID获取文章]: #根据文章id获取文章
