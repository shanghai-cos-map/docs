# 管理端景点修改单 API

本文档覆盖以下管理端景点修改单接口：

- GET /admin/spots/edits
- PATCH /admin/spots/edits/:id/approve
- PATCH /admin/spots/edits/:id/reject

修改单对象结构见 [../spots.md](../spots.md)。

## GET /admin/spots/edits

- 认证：管理员

### 修改单列表查询参数

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| page | int | 是 | 页码，从 1 开始 |
| size | int | 是 | 每页数量，1 到 50 |

### 修改单列表成功响应

返回 SpotEditRequest 数组。

## PATCH /admin/spots/edits/:id/approve

- 认证：管理员

### 通过修改单路径参数

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | uint64 | 是 | 修改单 ID |

### 通过修改单成功响应

无 data。

### 通过修改单说明

- 会将修改单状态更新为 approved。
- 会把 changes 中的内容应用到原始景点。
- reviewer 会使用当前 JWT 用户名。
- 审核成功后会同步更新搜索索引。

## PATCH /admin/spots/edits/:id/reject

- 认证：管理员

### 驳回修改单路径参数

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | uint64 | 是 | 修改单 ID |

### 驳回修改单成功响应

无 data。

### 驳回修改单说明

- 会将修改单状态更新为 rejected。
- reviewer 会使用当前 JWT 用户名。

## 错误处理补充

- 修改单不是 pending 状态时，当前实现会直接返回 500，而不是更细粒度的 409 或 400。
- 删除不存在的资源时，部分路径会表现为成功，部分路径会落到 500，取决于底层 DAO 和服务返回值。
