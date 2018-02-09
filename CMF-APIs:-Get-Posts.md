* [根据ID获取图文素材][] GET cms/post/{postId}
* [获取发表过某类型图文素材的所有年份](#获取发表过某类型图文素材的所有年份) GET cms/post/type/{type}:availableYears
* [按类型读取图文素材](#按类型读取图文素材) GET cms/post/type/{type}?year={year}&top={true|false}&max={max}
* [按类型读取图文素材(分页模式)](#按类型读取图文素材分页模式) GET cms/post/type/{type}:pageMode?pageSize={pageSize}&pageIndex={pageIndex}
* [按类型读取图文素材(瀑布流模式)](#按类型读取图文素材瀑布流模式) GET cms/post/type/{type}:cascadeMode?t={oldestPublishDate}&max={max}

## 根据ID获取图文素材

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
    "themePicturePath": "/demo/image/56567124-576c-4ecc-886f-6200531980da",
    "attachments": [
        {
            "id": "a0e845e1-b997-4316-a920-c82207139ef5",
            "fileId": "eac7f375-d4b6-484a-8d61-f2e2b4865dbe",
            "postId": "e19710a8-5f1b-476e-8bb0-5fdacf5f970c",
            "fileName": "file2.doc",
            "order": 0
        }
    ]
}
```
|字段名称|字段类型|字段说明|
|---|---|---|
|id|string|图文素材ID|
|type|string|类型|
|locale|string|语言|
|title|string|标题|
|themePictureArchiedFileId|string|题图文件ID|
|themePicturePath|string|题图文件路径|
|authorId|string|作者用户ID|
|authorUsername|string|作者用户名|
|createDate|date|创建时间|
|updateDate|date|发布时间|
|content|html|图文素材内容|
|order|int|顺序|
|top|boolean|是否置顶|
|approved|boolean|是否审核通过|
|attachments.fileId|String|附件文件归档ID,可用于下载文件|
|attachments.fileName|String|附件文件原始文件名|
|attachments.order|int|附件顺序|

## 获取发表过某类型图文素材的所有年份

### 接口地址

```
GET cms/post/type/{type}:availableYears
```
|参数名称|参数类型|参数说明|是否必填|默认值|
|---|---|---|---|---|
|type|string|类型|是|无|

### 接口响应

```json
[
    "2013",
    "2015",
    "2017"
]
```

## 按类型读取图文素材

### 接口地址

```
GET cms/post/type/{type}?year={year}&top={true|false}&max={max}
```

|参数名称|参数类型|参数说明|是否必填|默认值|
|---|---|---|---|---|
|type|string|类型|是|无|
|year|string|图文素材发布年份, yyyy格式, 为空表示不限制年份|否|无|
|top|boolean|只读取置顶图文素材|否|false|
|max|int|查询结果数量限制, 取值范围[1,100]|否|20|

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
字段说明参考[根据ID获取图文素材][]

## 按类型读取图文素材(分页模式)

### 接口地址

```
GET cms/post/type/{type}:pageMode?pageSize={pageSize}&pageIndex={pageIndex}
```

|参数名称|参数类型|参数说明|是否必填|默认值|
|---|---|---|---|---|
|pageSize|int|每页数量|是|无|
|pageIndex|int|页码,从1开始|是|无|

返回字段说明参考[根据ID获取图文素材][]

## 按类型读取图文素材(瀑布流模式)

> 按素材发布时间顺序，通过指定已获取素材中最旧一篇的发布时间和查询数量读取图文素材，置顶的素材会优先返回，适合用作瀑布流展示

### 接口地址

```
GET cms/post/type/{type}:cascadeMode?t={oldestPublishDate}&max={max}
```

|参数名称|参数类型|参数说明|是否必填|默认值|
|---|---|---|---|---|
|type|string|类型|是|无|
|t|timestamps(3)|已获取素材中最旧一篇的发布时间, 为空则返回最新的素材|否|无|
|max|int|查询结果数量限制, 取值范围[1,100]|否|20|

返回字段说明参考[根据ID获取图文素材][]

[根据ID获取图文素材]: #根据id获取图文素材