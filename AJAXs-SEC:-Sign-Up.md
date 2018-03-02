* [验证用户名是否合法](#验证用户名是否合法)
* [验证注册邮箱是否合法](#验证注册邮箱是否合法)
* [验证注册手机号是否合法](#验证注册手机号是否合法)
* [验证注册密码是否合法](#验证注册密码是否合法)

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

与[验证用户名是否合法](验证用户名是否合法)相同

## 验证注册手机号是否合法

### 请求

```
GET validMobile?mobile={mobile}
```

### 响应

与[验证用户名是否合法](验证用户名是否合法)相同

## 验证注册密码是否合法

### 请求

```
GET validPassword?password={password}
```

### 响应

与[验证用户名是否合法](验证用户名是否合法)相同
