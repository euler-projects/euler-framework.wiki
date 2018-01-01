## 系统属性

### 系统属性列表

|属性名|属性说明|
|---|---|
|__ADMIN_DASHBOARD_BRAND_ICON|后台管理图标路径|
|__ADMIN_DASHBOARD_BRAND_TEXT|后台管理标题名称|
|__ADMIN_PATH|管理页面目录|
|__ASSTES_PATH|静态资源目录, 包含站点类目录, 不以```"/"```结束|
|__CONTEXT_PATH|站点根目录, 以```"/"```开始, 不以```"/"```结束, 如根目录为```"/"```,则返回```""```|
|__COPYRIGHT_HOLDER|版权所有人名称|
|__DEBUG_MODE|调试模式: ```true,false```|
|__FILE_DOWNLOAD_PATH|文件下载目录, 包含站点类目录, 不以```"/"```结束|
|__FILE_UPLOAD_ACTION|文件上传action名称|
|__FRAMEWORK_VERSION|框架版本号|
|__IMAGE_DOWNLOAD_PATH|图片下载目录, 包含站点类目录, 不以```"/"```结束|
|__LOCALE|当前设置的国家/地区|
|__LOCALE_COOKIE_NAME|国家/地区Cookie名称|
|__PROJECT_BUILDTIME|编译时间(UTC)|
|__PROJECT_MODE|项目模式 ```DEVELOP,DEBUG,RC,RELEASE```|
|__PROJECT_VERSION|项目版本号|
|__SIGN_OUT_ACTION|用户注销Action|
|__SITENAME|网站名称|
|__VIDEO_DOWNLOAD_PATH|视频下载目录, 包含站点类目录, 不以```"/"```结束|
|__USER_INFO|当前登录用户信息|

* 用户信息对象

```json
{
    "userId": "010ac977-cab1-11e6-b0f1-000c295bed12",
    "username": "demo",
    "password": "",
    "authorities": [
        {
            "authority": "DEMO"
        }
    ],
    "accountNonExpired": true,
    "accountNonLocked": true,
    "credentialsNonExpired": true,
    "enabled": true
}
```

|属性名|属性说明|
|---|---|
|userId|用户ID|
|username|用户名|
|password|密码,永远为空|
|authorities|权限列表|
|accountNonExpired|永不过期|
|accountNonLocked|未锁定|
|credentialsNonExpired|密码未过期|
|enabled|已启用|

## JSP中系统属性的获取

使用EL表达式获取, 如```${__CONTEXT_PATH}```

## JavaScript中系统属性的获取

```
<script src="{webRoot}/dynamic-assets/system.js"></script>
```

所有系统属性均在```systemAttributes```对象中
