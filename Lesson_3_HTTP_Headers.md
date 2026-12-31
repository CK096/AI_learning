# Python API — HTTP Headers

## 1. 什么是 Headers？

Headers 是 HTTP Request 和 Response 中的额外信息，用于提供请求和回应的相关设置。

主要用途：

- 身份验证（Authentication）
- 指定数据格式
- 告诉服务器希望接收什么格式
- 提供其他请求相关信息

## 2. 常见 Headers

| Header | 用途 |
|---|---|
| `Content-Type` | 指定发送的数据格式 |
| `Accept` | 指定希望接收的数据格式 |
| `Authorization` | 提供身份验证资料 |
| `User-Agent` | 标识发出请求的客户端 |

### A. Content-Type

告诉服务器发送的数据是什么格式。

```python
headers = {
    "Content-Type": "application/json"
}
```

### B. Accept

告诉服务器希望接收什么格式的数据。

```python
headers = {
    "Accept": "application/json"
}
```

### C. Authorization

用于身份验证，例如使用 API Key 或 Token。

```python
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}
```

注意：`YOUR_API_KEY` 只是占位符，实际使用时需要替换成有效的 API Key。

## 3. Python 如何使用 Headers？

Requests 使用 `headers=` 参数传递 Headers。

```python
import requests

url = "https://jsonplaceholder.typicode.com/posts/1"

headers = {
    "Accept": "application/json"
}

response = requests.get(url, headers=headers)

print(response.status_code)
print(response.json())
```

这里：

- `headers`：保存 Headers 的 Dictionary。
- `headers= headers`：将 Headers 传递给 API Request。
- `response`：保存 API 返回的 Response。

注意：变量名称可以自己决定，但 Requests 的参数名称必须写成 `headers`。

## 4. Headers 与 JSON Body 的区别

| 比较 | Headers | JSON Body |
|---|---|---|
| 主要用途 | 提供请求相关信息 | 传递实际数据 |
| 常见内容 | Token、数据格式 | 标题、文章内容、用户资料 |
| Requests 参数 | `headers=` | `json=` |

POST 示例：

```python
import requests

url = "https://jsonplaceholder.typicode.com/posts"

headers = {
    "Accept": "application/json"
}

data = {
    "title": "Learning API",
    "body": "Learning Headers",
    "userId": 1
}

response = requests.post(
    url,
    headers=headers,
    json=data
)

print(response.status_code)
print(response.json())
```

Requests 使用 `json=` 发送 JSON 时，会自动设置合适的 `Content-Type`，通常不需要手动添加。

## 5. Request Headers 与 Response Headers

HTTP 通信有两种 Headers：

### Request Headers

由 Python 客户端发送给 API Server。

```python
response = requests.get(url, headers=headers)
```

### Response Headers

由 API Server 返回给 Python 客户端。

```python
print(response.headers)
```

可以通过以下方式查看：

```python
print(response.headers)
print(response.headers.get("Content-Type"))
```

## 6. Headers 与身份验证

许多真实 API 需要身份验证。

例如：

```python
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

response = requests.get(url, headers=headers)
```

常见状态码：

| Status Code | 意义 |
|---|---|
| 200 | OK |
| 401 | Unauthorized |
| 403 | Forbidden |

注意：API Key 不应该直接公开或上传到 GitHub。实际项目中应使用环境变量保存密钥。

## 7. API Request 完整结构

```python
import requests

url = "https://example.com/api"

headers = {
    "Accept": "application/json",
    "Authorization": "Bearer YOUR_API_KEY"
}

data = {
    "title": "Learning API"
}

response = requests.post(
    url,
    headers=headers,
    json=data
)

print(response.status_code)
print(response.json())
```

## 8. 本课总结

| 知识 | 作用 |
|---|---|
| `headers=` | 发送 Request Headers |
| `Content-Type` | 指定发送的数据格式 |
| `Accept` | 指定希望接收的数据格式 |
| `Authorization` | 身份验证 |
| `response.headers` | 查看 Response Headers |
| `response.headers.get()` | 读取指定 Response Header |

**核心理解：**

HTTP Method 决定请求要执行什么操作，Headers 提供身份验证和其他通信信息，JSON Body 则负责传递实际数据。

:::
