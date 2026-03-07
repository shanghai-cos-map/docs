# 景点 API

本文档覆盖 /api/v1/spots 下的接口。

标签结构请见 [tags.md](tags.md)，图片上传结构请见 [pictures.md](pictures.md)。

## 公共对象

### Location

景点位置返回为 GeoJSON 风格对象：

```json
{
  "type": "Point",
  "coordinates": [121.4737, 31.2304]
}
```

coordinates 顺序固定为 [longitude, latitude]。

### Extra

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| ticket | string | 门票信息 |
| pedestrian_flow | string | 人流量，代码注释中推荐 low、medium、high_in_weekend、high |
| public_transit | string | 公共交通，代码注释中推荐 bus、none、subway |
| lighting | string | 架灯信息 |
| facilities.toilet | bool | 是否有厕所 |
| facilities.park | bool | 是否有停车场 |
| other_limit | string | 其他限制 |
| scene_type | string | indoor、outdoor、other |

### SpotResponse

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | uint64 | 景点 ID |
| name | string | 景点名称 |
| description | string | 描述 |
| location | object | 位置对象，见 Location |
| address | string | 地址 |
| status | string | pending、active、closed |
| view_count | int32 | 浏览量 |
| creator | string | 创建者 |
| created_at | string | RFC3339 时间字符串 |
| extra | object | 附加信息，见 Extra |
| tags | object[] | 标签列表，元素结构见 [tags.md](tags.md) |
| pictures | object[] | 图片列表，元素字段见下表 |

### SpotResponse.pictures 项

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| url | string | 图片访问 URL |
| name | string | 图片名称，可能省略 |
| creator | string | 上传者 |
| created_at | string | RFC3339 时间字符串 |

### SpotEditRequest

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | uint64 | 修改单 ID |
| spot_id | uint64 | 对应景点 ID |
| submitter | string | 提交人用户名 |
| changes | object | 变更内容，字段见下表 |
| status | string | pending、approved、rejected |
| reviewer | string | 审核人；未审核时通常为空 |
| created_at | string | 创建时间 |
| updated_at | string | 更新时间 |

SpotEditRequest.changes 可包含以下字段：name、description、longitude、latitude、address、extra、tag_ids、pic_ids、comments。

### SpotComment

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | uint64 | 评论 ID |
| spot_id | uint64 | 景点 ID |
| content | string | 评论内容 |
| creator | string | 评论创建者 |
| created_at | string | 创建时间 |

## GET /spots/list

- 认证：否

### 景点列表查询参数

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| active_only | bool | 否 | 默认 true；true 仅返回 active，false 返回除 pending 外的景点 |
| page | int | 是 | 页码，从 1 开始 |
| size | int | 是 | 每页数量，1 到 50 |

### 景点列表成功响应

返回 SpotResponse 数组。

## POST /spots/create

- 认证：是
- Content-Type：application/json

### 创建景点请求体

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| name | string | 是 | 1 到 100 位 |
| description | string | 否 | 景点描述 |
| longitude | number | 是 | -180 到 180 |
| latitude | number | 是 | -90 到 90 |
| address | string | 是 | 地址 |
| creator | string | 是 | 创建者名称；当前实现不会自动取 JWT 用户名 |
| extra | object | 否 | 见 Extra |
| tag_ids | uint64[] | 否 | 关联标签 ID 列表 |
| pic_ids | uint64[] | 否 | 关联图片 ID 列表 |

### 创建景点成功响应

返回 SpotResponse。

### 创建景点说明

- 新建景点的 status 固定为 pending。
- 创建成功后会同步到搜索索引，但列表接口默认不会返回 pending 数据。

## POST /spots/search

- 认证：否
- Content-Type：application/json

### 搜索景点请求体

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| query | string | 否 | 全文搜索关键词，会匹配 name、description、address |
| address | string | 否 | 地址匹配 |
| location | object | 否 | 地理过滤；字段见下表 |
| active_only | bool | 否 | 默认 true |
| creator | string | 否 | 创建者用户名 |
| tags | uint64[] | 否 | 标签 ID 列表 |
| page | int | 是 | 页码，从 1 开始 |
| size | int | 否 | 默认 10，最大 50 |
| sort_by | string | 否 | created_at、updated_at、distance、hot |
| sort_order | string | 否 | asc 或 desc；缺省时按 desc 处理 |

### 搜索中的 location 子对象

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| longitude | number | 是 | -180 到 180 |
| latitude | number | 是 | -90 到 90 |
| radius | number | 否 | 半径，单位米 |

### 搜索景点成功响应

返回 SpotResponse 数组。

### 搜索景点说明

- 当 sort_by = distance 时，location 必须提供，否则返回 400。
- 未显式指定 sort_by 时，后端默认按 created_at desc 排序。

## PATCH /spots/view_count/:id

- 认证：否

### 浏览量路径参数

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | uint64 | 是 | 景点 ID |

### 浏览量成功响应

无 data。

## POST /spots/edit

- 认证：是
- Content-Type：application/json

### 提交修改请求体

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| spot_id | uint64 | 是 | 景点 ID |
| name | string | 否 | 新名称 |
| description | string | 否 | 新描述 |
| longitude | number | 否 | 新经度 |
| latitude | number | 否 | 新纬度 |
| address | string | 否 | 新地址 |
| extra | object | 否 | 新扩展信息 |
| tag_ids | uint64[] | 否 | 新标签 ID 列表 |
| pic_ids | uint64[] | 否 | 新图片 ID 列表 |
| comments | string[] | 否 | 修改备注 |

### 提交修改成功响应

返回 SpotEditRequest。

### 提交修改说明

- submitter 由 JWT 当前用户名自动填充。
- 提交后 status 固定为 pending，需要管理员审核。

## GET /spots/:id/comments

- 认证：否

### 评论路径参数

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | uint64 | 是 | 景点 ID |

### 评论查询参数

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| page | int | 是 | 页码，从 1 开始 |
| size | int | 是 | 每页数量，1 到 50 |

### 评论成功响应

返回 SpotComment 数组。
