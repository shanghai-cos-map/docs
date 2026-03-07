# 用户与认证 API

本文档对应 /api/v1/user 下的全部接口。

## 公共对象

### 注册返回 UserResponse

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | uint64 | 用户 ID |
| name | string | 用户名 |
| nick_name | string | 昵称；为空时会回退为用户名 |
| email | string | 邮箱 |
| sex | int | 0 男，1 女，2 其他 |
| status | string | normal、banned、verifying |
| is_admin | bool | 是否管理员 |
| created_at | string | RFC3339 时间字符串 |

### 当前用户 UserInfo

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | uint64 | 用户 ID |
| name | string | 用户名 |
| nick_name | string | 昵称；为空时会回退为用户名 |
| email | string | 邮箱 |
| sex | int | 0 男，1 女，2 其他 |
| is_admin | bool | 是否管理员 |
| avatar_url | string | 头像 URL，没有头像时省略 |

## PUT /user/register

- 认证：否
- Content-Type：application/json

### 注册请求体

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| username | string | 是 | 5 到 50 位；服务层还要求只包含字母、数字、下划线 |
| nick_name | string | 否 | 最长 50 位 |
| email | string | 是 | 长度 4 到 50，且必须是合法邮箱 |
| password | string | 是 | 至少 6 位 |
| sex | int | 是 | 当前控制器校验为 0、1、3；实体定义为 0、1、2 |

### 注册成功响应

返回 UserResponse。新注册用户的 status 会是 verifying。

### 注册说明

- 注册成功后会发送邮箱验证邮件。
- 用户在完成邮箱验证前不能登录。
- 用户名重复、邮箱重复、邮箱格式错误等问题都会返回 400。

## POST /user/login

- 认证：否
- Content-Type：application/json

### 登录请求体

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| username | string | 是 | 用户名 |
| password | string | 是 | 密码 |

### 登录成功响应

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| token | string | JWT token |
| expire | string | 过期时间，RFC3339 |
| user_id | number | 当前用户 ID |
| name | string | 用户名 |
| is_admin | bool | 是否管理员 |

### 登录示例

```json
{
  "code": 200,
  "message": "Success",
  "data": {
    "token": "JWT_TOKEN",
    "expire": "2026-03-14T10:00:00Z",
    "user_id": 12,
    "name": "alice",
    "is_admin": false
  }
}
```

### 登录说明

- 用户状态为 banned 时会返回 401。
- 邮箱未验证时会返回 401，message 为 email not verified。
- token 默认有效期为 7 天。

## POST /user/refresh

- 认证：是
- Token 位置：Authorization 头或 query token
- Content-Type：application/json

### 刷新请求体

无。

### 刷新成功响应

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| token | string | 刷新的 JWT token |
| expire | string | 新过期时间，RFC3339 |

### 刷新说明

- 需要携带一个仍可刷新范围内的 token。

## POST /user/verify

- 认证：否
- 参数位置：query

### 验证参数

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| token | string | 是 | 邮箱验证 token |

### 验证成功响应

```json
{
  "message": "email verified successfully"
}
```

### 验证说明

- 这是一个 POST 接口，但 token 来自 query 参数，而不是 JSON body。
- token 无效或过期时返回 400。

## POST /user/reset-password/code

- 认证：否
- Content-Type：application/json

### 发送验证码请求体

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| username | string | 是 | 至少 5 位 |
| email | string | 是 | 与用户名绑定邮箱一致 |

### 发送验证码成功响应

无 data。

### 发送验证码说明

- 后端会发送 6 位验证码邮件。
- 验证码有效期 5 分钟。
- 用户名和邮箱不匹配时返回 400，message 为 email does not match。

## PATCH /user/reset-password

- 认证：否
- Content-Type：application/json

### 重置密码请求体

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| username | string | 是 | 至少 5 位 |
| code | string | 是 | 6 位验证码 |
| new_password | string | 是 | 至少 6 位 |

### 重置密码成功响应

无 data。

### 重置密码说明

- 验证码错误或过期时返回 400。

## GET /user/me

- 认证：是
- Token 位置：Authorization 头或 query token

### 当前用户请求参数

无。

### 当前用户成功响应

返回 UserInfo。

### 当前用户说明

- 未携带有效 token 时返回 401。

## PATCH /user/info

- 认证：是
- Content-Type：application/json

### 更新资料请求体

以下字段至少传一个：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| nick_name | string | 否 | 新昵称 |
| sex | int | 否 | 仅允许 0、1、2 |
| avatar_id | uint64 | 否 | 头像图片 ID；传 0 可清空头像 |

### 更新资料成功响应

无 data。

### 更新资料说明

- 三个字段都不传时返回 400，message 为 no fields to update。
- avatar_id 非 0 时，后端会校验对应图片是否存在。

## PATCH /user/password

- 认证：是
- Content-Type：application/json

### 修改密码请求体

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| old_password | string | 是 | 旧密码，至少 6 位 |
| new_password | string | 是 | 新密码，至少 6 位 |

### 修改密码成功响应

无 data。

### 修改密码说明

- 旧密码不正确时返回 400，message 为 old password is incorrect。
- 修改成功后不会自动刷新 token。
