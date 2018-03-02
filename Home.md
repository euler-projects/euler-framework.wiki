## 简介

欧拉框架是一个面向快速建站需求的Java WEB框架，提供丰富的视图渲染支持、ajax支持、统一的异常处理、用户权限控制等功能。使用此框架，开发者可快速构建健壮的WEB站点。

## 快速开始

```xml
<dependency>
    <groupId>net.eulerframework</groupId>
    <artifactId>euler-web-core</artifactId>
    <version>0.3.0</version>
</dependency>
```

## 核心说明

* [多语言切换](Core%3A-i18n)
* [系统属性](Core%3A-System-Attribute)

## 基础页面

```
/
|--signup 注册
|--signup?t=basic 带有基本用户信息的注册页
|--signin 登录
|--signout 注销
|--reset-password 重置密码
|--settings 设置相关
| |--account 账号相关
| | |--change-password 修改密码
|--error-{errorCode} 错误页面
|
|--admin/ 后台管理
```

## AJAXs

* [使用说明](AJAXs%3A-Quick-Guide)
* 用户相关
    * [注册相关](AJAXs%3A-SEC-Sign-Up)
    * [密码相关](AJAXs%3A-SEC-Password)

## CMF

> CMF是一个附加模块，具有基本的内容管理功能

### Maven

```xml
<dependency>
    <groupId>net.eulerframework</groupId>
    <artifactId>euler-web-cmf</artifactId>
    <version>0.0.1-SNAPSHOT</version>
</dependency>
```

### APIs

* [CMF API 使用说明](CMF-APIs%3A-Quick-Guide)
* [获取图片](CMF-APIs%3A-Get-Slides)
* [获取图文素材](CMF-APIs%3A-Get-Posts)

