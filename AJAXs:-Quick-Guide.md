## 身份验证

Ajax请求通过携带session id进行身份认证，所以使用前必须先登录网站

## 跨域访问

Ajax请求支持跨域，但需要指定```withCredentials = true```

## 未登录或session无效

```json
{
    "cmd": "REDIRECT",
    "location": "http://localhost:8080/design/signin"
}
```

> HTTP Status为401,响应体中包含登录页面地址,可获取并自行跳转。
