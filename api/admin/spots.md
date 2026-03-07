# 管理端景点 API

本文档覆盖以下管理端景点接口：

- GET /admin/spots/pending
- PATCH /admin/spots/:id/approve
- DELETE /admin/spots/:id

景点对象结构见 [../spots.md](../spots.md)。

## GET /admin/spots/pending

- 认证：管理员

### 待审核景点查询参数

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| page | int | 是 | 页码，从 1 开始 |
| size | int | 是 | 每页数量，1 到 50 |

### 待审核景点成功响应

返回待审核景点数组，元素为 SpotResponse。

## PATCH /admin/spots/:id/approve

- 认证：管理员

### 审批景点路径参数

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | uint64 | 是 | 景点 ID |

### 审批景点成功响应

无 data。

### 审批景点说明

- 会将景点状态更新为 active。
- 审批成功后会同步到搜索索引。

## DELETE /admin/spots/:id

- 认证：管理员

### 删除景点路径参数

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | uint64 | 是 | 景点 ID |

### 删除景点成功响应

无 data。

### 删除景点说明

- 删除景点时会同时删除搜索索引中的对应文档。
- 如果该景点关联图片，还会一并删除图片记录与 OSS 文件。
