# 标签 API

本文档覆盖 /api/v1/tags 下的接口。

## 公共对象

### Tag

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | uint64 | 标签 ID |
| name | string | 标签名 |
| creator | string | 创建者 |
| category | string | 标签分类 |

### TagWithCount

在 Tag 基础上追加一个 count 字段，表示关联景点数量。

## GET /tags/list

- 认证：否

### 标签列表查询参数

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| category | string | 否 | 按分类过滤 |
| page | int | 是 | 页码，从 1 开始 |
| size | int | 是 | 每页数量，1 到 50 |
| with_count | bool | 否 | 为 true 时返回 TagWithCount |

### 标签列表成功响应

- with_count = false 或未传：返回 Tag 数组。
- with_count = true：返回 TagWithCount 数组，并按 count desc 排序。

## POST /tags/create

- 认证：是
- Content-Type：application/json

### 创建标签请求体

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| name | string | 是 | 1 到 50 位 |
| category | string | 是 | 1 到 50 位 |
| creator | string | 否 | 创建者；不传时服务层会回退为 system |

### 创建标签成功响应

返回 Tag。

### 创建标签说明

- 虽然接口需要登录，但当前实现不会自动写入 JWT 用户名。
- 同分类下标签重名时返回 400。
