# 管理端用户 API

本文档覆盖以下管理端用户接口：

- DELETE /admin/user/ban

## DELETE /admin/user/ban

- 认证：管理员
- Content-Type：application/json

### 封禁用户请求体

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | uint64 | 否 | 用户 ID |
| name | string | 否 | 用户名 |

### 封禁用户成功响应

无 data。

### 封禁用户说明

- id 和 name 至少传一个，否则返回 400。
- 如果 id 与 name 同时提供，代码会优先使用 id。
- 这是一个 DELETE 接口，但参数来自 JSON body。
