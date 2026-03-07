# API 文档

本文档基于 backend 当前代码实现整理，覆盖 /api/v1 下全部已注册路由。它不是自动生成的 OpenAPI 文档；如果文档与代码行为不一致，应以后端实现为准。

## 基本信息

- 基础路径：/api/v1
- 默认内容类型：application/json
- 图片上传内容类型：multipart/form-data
- Hertz 全局请求体上限：16 MiB
- 图片服务单文件上限：10 MiB
- 图片服务允许扩展名：.jpg、.jpeg、.png、.webp

## 统一响应格式

成功响应：

```json
{
  "code": 200,
  "message": "Success",
  "data": {}
}
```

当接口没有返回数据时，data 字段会被省略：

```json
{
  "code": 200,
  "message": "Success"
}
```

错误响应：

```json
{
  "code": 400,
  "message": "具体错误信息"
}
```

未做细分处理的服务端异常会返回：

```json
{
  "code": 500,
  "message": "Internal Server Error: ..."
}
```

## 认证与权限

- 登录接口返回 JWT，默认有效期 7 天。
- 刷新接口要求携带已有 token，最大刷新窗口也是 7 天。
- Token 支持两种携带方式：
  - 请求头 Authorization: Bearer JWT_TOKEN
  - 查询参数 token=JWT_TOKEN
- /admin 下全部接口都要求：
  - 先通过 JWT 认证
  - 当前用户 is_admin 为 true
- 未认证时返回 401，非管理员访问管理端返回 403。
- 未完成邮箱验证的用户不能登录。

## 枚举与约定

| 项目 | 取值 | 说明 |
| --- | --- | --- |
| user.sex | 0 / 1 / 2 | 0 男，1 女，2 其他 |
| user.status | normal / banned / verifying | 用户状态 |
| spot.status | pending / active / closed | 景点状态 |
| spot_edit.status | pending / approved / rejected | 景点修改单状态 |
| extra.scene_type | indoor / outdoor / other | 场景类型 |
| search.sort_by | created_at / updated_at / distance / hot | 景点搜索排序方式 |
| search.sort_order | asc / desc | 升序或降序 |

补充说明：注册接口的 sex 入参校验当前写成了 0、1、3，但实体定义实际为 0、1、2。本文档在枚举说明中按照实体与其他接口的统一定义记录为 0、1、2，同时建议以后端修正该校验。

## 已知实现特征

- 多个写接口虽然要求登录，但 creator 并不是后端从 JWT 自动填充，而是仍然要求客户端显式传入。涉及景点创建、标签创建、图片上传。
- 邮箱验证接口使用 POST，但验证码 token 放在 query 中，而不是请求体中。
- 部分业务异常没有映射到 4xx，当前实现会直接落到 500。调用方需要根据 message 文案辅助定位。

## 文档索引

- [用户与认证](user.md)
- [景点](spots.md)
- [标签](tags.md)
- [图片](pictures.md)
- [管理端总览](admin/README.md)

## 路由总览

### 用户与认证

- PUT /user/register
- POST /user/login
- POST /user/refresh
- POST /user/verify
- POST /user/reset-password/code
- PATCH /user/reset-password
- GET /user/me
- PATCH /user/info
- PATCH /user/password

### 景点

- GET /spots/list
- POST /spots/create
- POST /spots/search
- PATCH /spots/view_count/:id
- POST /spots/edit
- GET /spots/:id/comments

详见 [spots.md](spots.md)。

### 标签

- GET /tags/list
- POST /tags/create

详见 [tags.md](tags.md)。

### 图片

- POST /pictures/upload

详见 [pictures.md](pictures.md)。

### 管理端

- GET /admin/spots/pending
- PATCH /admin/spots/:id/approve
- DELETE /admin/spots/:id
- DELETE /admin/user/ban
- DELETE /admin/pics/:id
- GET /admin/spots/edits
- PATCH /admin/spots/edits/:id/approve
- PATCH /admin/spots/edits/:id/reject

详见 [admin/README.md](admin/README.md)。
