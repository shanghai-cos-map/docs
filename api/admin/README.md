# 管理端 API

本文档覆盖 /api/v1/admin 下的接口。

## 权限要求

- 所有接口都要求携带有效 JWT。
- 当前用户必须满足 is_admin = true。
- 未认证时返回 401。
- 已认证但不是管理员时返回 403。

## 文档索引

- [景点审核与删除](spots.md)
- [用户管理](users.md)
- [图片管理](pictures.md)
- [景点修改单](spot-edits.md)

## 路由总览

### 景点审核与删除

- GET /admin/spots/pending
- PATCH /admin/spots/:id/approve
- DELETE /admin/spots/:id

### 用户管理

- DELETE /admin/user/ban

### 图片管理

- DELETE /admin/pics/:id

### 景点修改单

- GET /admin/spots/edits
- PATCH /admin/spots/edits/:id/approve
- PATCH /admin/spots/edits/:id/reject
