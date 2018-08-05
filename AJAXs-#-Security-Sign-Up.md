* [新用户注册](#新用户注册)
* [验证用户名是否合法](#验证用户名是否合法)
* [验证注册邮箱是否合法](#验证注册邮箱是否合法)
* [验证注册手机号是否合法](#验证注册手机号是否合法)
* [验证注册密码是否合法](#验证注册密码是否合法)

## 新用户注册

### 请求

```
POST signup
```
|参数名称|数据类型|参数说明|是否必填|默认值|
|---|---|---|---|---|
|username|string|用户名|否|无|
|email|string|邮箱|否|无|
|mobile|string|手机号|否|无|
|password|string|密码|是|无|

> * 用户名, 邮箱, 手机号至少需要填写一个, 当不填写用户名时, 系统会随机生成一个用户名
> * 本接口还可以传递附加数据, 以额外的参数给出即可, 传递附加数据需自行实现可以处理传递数据的```EulerUserExtraDataProcessor```, 详细可参考JavaDoc.
> * 本接口可以使用```application/json```格式传递复杂数据, 使用该格式时, 上表中的参数作为json的一级属性传递
>
> 一段json格式的注册数据, 其中```userType```作为```EulerUserExtraDataProcessor```识别标识符
> ```json
> {
>     "mobile": "00000000000",
>     "password": "password",
>     "userType": "basic",
>     "gender": "MALE",
>     "address": "XXX"
> }
> ```

### 响应

用户ID

## 验证用户名是否合法

### 请求

```
GET validUsername?username={username}
```

### 响应

* 用户名合法则响应为200，响应内容为空

```
```

* 用户名不合法则响应为400，响应内容为标准异常响应

```json
{
    "error": "parameter_not_meet_requirement",
    "error_code": 704003,
    "error_description": "用户名格式不符合要求"
}
```

## 验证注册邮箱是否合法

### 请求

```
GET validEmail?email={email}
```

### 响应

与[验证用户名是否合法](#验证用户名是否合法)相同

## 验证注册手机号是否合法

### 请求

```
GET validMobile?mobile={mobile}
```

### 响应

与[验证用户名是否合法](#验证用户名是否合法)相同

## 验证注册密码是否合法

### 请求

```
GET validPassword?password={password}
```

### 响应

与[验证用户名是否合法](#验证用户名是否合法)相同
