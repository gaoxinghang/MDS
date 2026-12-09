# Web 网络基础速查

网页和 API 通常用 HTTP 通信：客户端发送请求，服务器返回响应。
本文用 HTTP/1.1 展示报文格式，状态码的含义也适用于 HTTP/2 和 HTTP/3。

[TOC]

## 网络请求格式

**请求由请求行、请求头、空行和可选的请求体组成。**

```http
POST /items?notify=true HTTP/1.1
Host: api.example.com
Accept: application/json
Content-Type: application/json
Content-Length: 14

{"name":"pen"}
```

| 部分 | 含义 |
| --- | --- |
| `POST /items?notify=true HTTP/1.1` | 请求行：方法、请求目标、HTTP 版本 |
| `/items` | 路径，表示要访问的资源或接口 |
| `notify=true` | 查询参数，放在路径后的 `?` 之后，多个参数用 `&` 分隔 |
| `Host` | 指定请求发往哪个主机，必要时包含端口 |
| `Accept` | 告诉服务器客户端希望收到哪种格式的响应 |
| `Content-Type` | 说明请求体是什么格式，这里是 JSON |
| `Content-Length` | 请求体的字节数 |
| 空行 | 标记请求头结束，即使没有请求体也要保留 |
| `{"name":"pen"}` | 请求体，存放发给服务器的数据 |

| 常用方法 | 用途 |
| --- | --- |
| `GET` | 获取资源，通常不带请求体 |
| `POST` | 提交数据，例如创建资源 |
| `PUT` | 用请求体提供的完整内容替换目标资源，也可用于创建 |
| `PATCH` | 对资源做部分修改 |
| `DELETE` | 删除目标资源 |

> 路径参数是路径的一部分，如 `/items/3` 中的 `3`；查询参数在 `?` 后；
> 请求体在空行后。FastAPI 如何读取这三类参数，见 [FastAPI.md](FastAPI.md)。

## 网络响应格式

**响应由状态行、响应头、空行和可选的响应体组成。**

```http
HTTP/1.1 201 Created
Content-Type: application/json
Content-Length: 21
Location: /items/3

{"id":3,"name":"pen"}
```

| 部分 | 含义 |
| --- | --- |
| `HTTP/1.1 201 Created` | 状态行：HTTP 版本、状态码、原因短语 |
| `Content-Type` | 响应体的格式，这里是 JSON |
| `Content-Length` | 响应体的字节数 |
| `Location` | 这里指新资源的位置；在重定向响应中表示要跳转的位置 |
| 空行 | 标记响应头结束 |
| `{"id":3,"name":"pen"}` | 响应体，可包含 JSON、网页、图片等内容 |

> `204`、`304` 和对 `HEAD` 请求的响应没有响应体。判断结果看状态码，
> 不要依赖 `Created` 这样的原因短语；HTTP/2 和 HTTP/3 不传这个短语。

## 常用状态码及其含义

**先看首位数字判断结果类别，再看具体状态码。**

| 范围 | 含义 |
| --- | --- |
| `1xx` | 临时信息，请求还在处理 |
| `2xx` | 请求成功 |
| `3xx` | 需要进一步处理，例如跳转或复用缓存 |
| `4xx` | 客户端侧错误，例如参数不对、未认证或权限不足 |
| `5xx` | 服务器侧错误，例如程序异常或上游服务超时 |

| 状态码 | 含义 |
| --- | --- |
| `200 OK` | 请求成功，例如查到数据 |
| `201 Created` | 请求成功，并创建了新资源 |
| `204 No Content` | 请求成功，但没有响应体，例如删除成功 |
| `301 Moved Permanently` | 资源永久迁移，新的地址见 `Location` |
| `302 Found` | 临时跳转，目标地址见 `Location` |
| `304 Not Modified` | 资源未变，可继续使用本地缓存 |
| `400 Bad Request` | 请求有误，例如 JSON 语法错误 |
| `401 Unauthorized` | 缺少有效的身份认证，例如未登录或令牌过期 |
| `403 Forbidden` | 服务器拒绝请求，例如已登录但没有权限 |
| `404 Not Found` | 找不到目标资源，例如物品编号不存在 |
| `405 Method Not Allowed` | 资源不支持这个方法，可用方法见 `Allow` |
| `409 Conflict` | 请求与资源当前状态冲突，例如创建了重复的用户名 |
| `413 Content Too Large` | 请求体太大，例如上传的文件超过大小限制 |
| `415 Unsupported Media Type` | 服务器不支持请求体的格式，例如接口只接收 JSON |
| `422 Unprocessable Content` | 请求体语法正确，但内容不符合规则，例如年龄为负数 |
| `429 Too Many Requests` | 请求太频繁，若有 `Retry-After`，按其提示重试 |
| `500 Internal Server Error` | 服务器遇到未预期的错误 |
| `502 Bad Gateway` | 网关收到上游服务的无效响应 |
| `503 Service Unavailable` | 服务暂时不可用，例如过载或维护 |
| `504 Gateway Timeout` | 网关未能及时收到上游服务的响应 |

> 容易混淆：`401` 是没有通过身份认证，`403` 是服务器拒绝访问；
> `502` 是上游响应无效，`504` 是等上游响应等超时了。
