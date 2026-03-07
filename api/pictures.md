# 图片 API

本文档覆盖 /api/v1/pictures 下的接口。

## 公共对象

### UploadPictureResponse

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | uint64 | 图片 ID |
| key | string | OSS key |
| url | string | 图片访问 URL |

## POST /pictures/upload

- 认证：是
- Content-Type：multipart/form-data

### 上传图片表单字段

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| file | file | 是 | 图片文件 |
| creator | string | 是 | 上传者；当前实现不会自动取 JWT 用户名 |
| name | string | 否 | 图片显示名 |

### 上传图片成功响应

返回 UploadPictureResponse。

### 上传图片说明

- 单文件限制 10 MiB。
- 全局请求体上限 16 MiB。
- 扩展名和 MIME 必须同时匹配，仅支持 jpg、jpeg、png、webp。

### 上传图片示例

```bash
curl -X POST "$HOST/api/v1/pictures/upload" \
  -H "Authorization: Bearer JWT_TOKEN" \
  -F "creator=alice" \
  -F "name=外滩夜景" \
  -F "file=@/path/to/picture.jpg"
```
