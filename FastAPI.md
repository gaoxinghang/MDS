# FastAPI 基础速查

FastAPI 是用于编写 HTTP API 的 Python 框架。它根据类型注解读取和校验请求数据，
并自动生成接口文档。本文示例使用 Python 3.11+ 和 Pydantic v2，各节可单独运行。

[TOC]

## FastAPI 与路由装饰器

**`FastAPI()` 创建应用，`@app.get()` 等装饰器把 HTTP 方法和路径绑定到函数。**

| 写法 | 含义 |
| --- | --- |
| `app = FastAPI()` | 创建应用对象 |
| `@app.get("/items")` | 处理 `GET /items` 请求 |
| `@app.post("/items")` | 处理 `POST /items` 请求 |
| `/docs` | 打开自动生成的交互式接口文档 |

```python
from fastapi import FastAPI


app = FastAPI()


@app.get("/items")
def list_items() -> list[str]:
  """返回物品名称列表。

  Returns:
      物品名称列表。
  """
  return ["pen", "notebook"]
```

把示例保存为 `main.py`，在所在目录执行：

```bash
python -m pip install 'fastapi[standard]'
fastapi dev main.py
```

启动后打开 `http://127.0.0.1:8000/docs`，可直接试发 `GET /items` 请求。

> 同一个路径可以注册不同的 HTTP 方法。需要调用可 `await` 的库时用 `async def`；
> 不要为了异步而把阻塞操作直接放进去，异步基础见 [async.md](async.md)。

## Path、Query 与 Body

**`Path()`、`Query()` 和 `Body()` 分别声明路径、查询字符串和请求体参数。**
可以用 [`Annotated`](typing.md#annotated) 给参数加校验规则。

| 写法 | 含义 |
| --- | --- |
| `item_id: Annotated[int, Path(gt=0)]` | 从路径读取大于 0 的整数 |
| `limit: Annotated[int, Query(ge=1)] = 10` | 从查询字符串读取整数，默认 10 |
| `item: Annotated[ItemInput, Body()]` | 从请求体读取并校验物品数据 |

```python
from typing import Annotated
from fastapi import Body, FastAPI, Path, Query
from pydantic import BaseModel


app = FastAPI()


class ItemInput(BaseModel):
  """表示请求体中的物品。

  Attributes:
      name: 物品名称。
  """

  name: str


@app.put("/items/{item_id}")
def update_item(
  item_id: Annotated[int, Path(gt=0)],
  item: Annotated[ItemInput, Body()],
  preview: Annotated[bool, Query()] = False,
) -> dict[str, int | str | bool]:
  """回显收到的路径参数、请求体和查询参数。

  Args:
      item_id: 路径中的物品编号。
      item: 请求体中的物品。
      preview: 是否预览，由查询字符串提供。

  Returns:
      从请求中读到的三个值。
  """
  return {"item_id": item_id, "name": item.name, "preview": preview}
```

发送 `PUT /items/3?preview=true`，JSON 请求体用 `{"name": "pen"}`，
会得到 `{"item_id": 3, "name": "pen", "preview": true}`。

> 不显式标注来源时，路径里同名的参数来自路径，普通标量默认来自查询字符串，
> `BaseModel` 参数默认来自请求体。路径参数总是必填；对普通查询参数，
> `str | None` 不代表可以省略，写成 `q: str | None = None` 才能省略并默认用 `None`。
> 模型字段校验见 [pydantic.md](pydantic.md)。

## response_model 与 status_code

**`response_model` 声明输出结构，`status_code` 指定成功时返回的状态码。**

| 写法 | 含义 |
| --- | --- |
| `response_model=ItemOutput` | 按单个物品模型校验并过滤返回数据 |
| `response_model=list[ItemOutput]` | 按同一个模型处理列表中的每个物品 |
| `status_code=201` | 正常返回时使用 `201 Created` |

```python
from fastapi import FastAPI
from pydantic import BaseModel


app = FastAPI()


class ItemOutput(BaseModel):
  """表示接口对外返回的物品。

  Attributes:
      name: 物品名称。
  """

  name: str


@app.post("/items", response_model=ItemOutput, status_code=201)
def create_item() -> dict[str, str]:
  """返回一条模拟创建成功的物品记录。

  Returns:
      包含对外字段和内部备注的物品记录。
  """
  return {"name": "pen", "internal_note": "demo"}
```

发出 `POST /items` 后，状态码是 `201`，响应体只有 `{"name": "pen"}`。

> 请求模型管客户端传进来的数据，响应模型管服务端返回的数据。若返回值缺少必填
> 字段，属于服务端错误，不是客户端请求校验失败的 `422`。

## HTTPException

**用 `raise HTTPException(...)` 提前结束当前处理，并返回指定的 HTTP 错误。**

| 写法 | 含义 |
| --- | --- |
| `raise HTTPException(status_code=404, detail="Item not found")` | 资源不存在 |
| `raise HTTPException(status_code=403, detail="Forbidden")` | 无权访问资源 |

```python
from fastapi import FastAPI, HTTPException


app = FastAPI()


@app.get("/items/{item_id}")
def read_item(item_id: int) -> dict[str, str]:
  """按编号查询示例物品。

  Args:
      item_id: 要查询的物品编号。

  Returns:
      包含物品名称的字典。

  Raises:
      HTTPException: 物品不存在时返回 404。
  """
  if item_id != 1:
    raise HTTPException(status_code=404, detail="Item not found")
  return {"name": "pen"}
```

> `GET /items/2` 的编号格式正确，只是找不到物品，所以代码主动返回 `404`；
> `GET /items/abc` 的编号不是整数，FastAPI 会在进入函数前直接返回 `422`。

## Depends

**让 FastAPI 调用依赖函数，并把返回值传给路由，适合复用分页等逻辑。**

| 写法 | 含义 |
| --- | --- |
| `limit: Annotated[int, Depends(get_limit)]` | 将依赖的返回值传给 `limit` |
| `Depends(get_limit, use_cache=False)` | 此处不复用同一次请求中已有的依赖结果 |

```python
from typing import Annotated
from fastapi import Depends, FastAPI, Query


app = FastAPI()


def get_limit(limit: Annotated[int, Query(ge=1, le=100)] = 10) -> int:
  """读取并返回校验过的分页条数。

  Args:
      limit: 查询参数中的每页条数。

  Returns:
      每页条数，范围为 1～100。
  """
  return limit


@app.get("/items")
def list_items(limit: Annotated[int, Depends(get_limit)]) -> list[str]:
  """按分页条数返回物品。

  Args:
      limit: 依赖函数提供的每页条数。

  Returns:
      截取后的物品名称列表。
  """
  return ["pen", "notebook"][:limit]
```

访问 `GET /items?limit=1` 会返回 `["pen"]`。路由函数不用再声明 `Query()`。

> `Depends(get_limit)` 传的是函数本身，不是 `get_limit()` 的调用结果。
> 同一次请求中，多处使用同一个依赖时，默认复用依赖结果，不会跨请求复用。

## APIRouter

**用 `APIRouter()` 把相关路由放在一起，再用 `include_router()` 挂到应用。**

| 写法 | 含义 |
| --- | --- |
| `APIRouter(prefix="/items", tags=["items"])` | 设置公共路径前缀和文档分组 |
| `@router.get("/{item_id}")` | 在子路由上注册接口 |
| `app.include_router(router)` | 将子路由注册到主应用 |

```python
from fastapi import APIRouter, FastAPI


app = FastAPI()
router = APIRouter(prefix="/items", tags=["items"])


@router.get("/{item_id}")
def read_item(item_id: int) -> dict[str, int]:
  """返回请求中的物品编号。

  Args:
      item_id: 路径中的物品编号。

  Returns:
      包含物品编号的字典。
  """
  return {"item_id": item_id}


app.include_router(router)
```

> 完整路径是 `GET /items/{item_id}`。拆文件时可以把 `router` 和路由函数放到
> `items.py`，再由 `main.py` 导入并注册；只创建 `router` 不会让接口生效。

## lifespan

**在应用启动时准备共享资源，在应用关闭时清理。**

| 写法 | 含义 |
| --- | --- |
| `FastAPI(lifespan=lifespan)` | 注册生命周期函数 |
| `yield` 之前 | 启动时执行，例如加载数据或打开连接池 |
| `yield` 之后 | 关闭时执行，例如释放共享资源 |

```python
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager
from fastapi import FastAPI, Request


@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[None]:
  """启动时加载物品列表，关闭时清理列表。

  Args:
      app: 持有共享状态的应用对象。

  Yields:
      None，暂停在应用运行期间。
  """
  app.state.items = ["pen", "notebook"]
  try:
    yield
  finally:
    app.state.items.clear()


app = FastAPI(lifespan=lifespan)


@app.get("/items")
def list_items(request: Request) -> list[str]:
  """读取应用启动时加载的物品。

  Args:
      request: 当前请求，用于访问应用状态。

  Returns:
      共享的物品名称列表。
  """
  return request.app.state.items
```

> `lifespan` 跟着应用启动和关闭走；`Depends` 跟着请求走。不要在每次请求的
> 依赖里重复创建本可以由整个应用共享的资源。

## TestClient

**不启动真实 HTTP 服务，就能向应用发请求并检查响应。**

| 写法 | 含义 |
| --- | --- |
| `with TestClient(app) as client:` | 创建测试客户端，并执行应用生命周期 |
| `client.get("/items/1")` | 发送 GET 请求 |
| `client.post("/items", json={"name": "pen"})` | 发送带 JSON 请求体的 POST 请求 |
| `response.status_code`、`response.json()` | 获取状态码和解析后的 JSON |

```python
from fastapi import FastAPI
from fastapi.testclient import TestClient


app = FastAPI()


@app.get("/items/{item_id}")
def read_item(item_id: int) -> dict[str, int]:
  """返回已校验的物品编号。

  Args:
      item_id: 路径中的物品编号。

  Returns:
      包含物品编号的字典。
  """
  return {"item_id": item_id}


with TestClient(app) as client:
  response = client.get("/items/1")
  invalid_response = client.get("/items/abc")

  assert response.status_code == 200
  assert response.json() == {"item_id": 1}
  assert invalid_response.status_code == 422
```

> `TestClient` 依赖 `httpx`，`fastapi[standard]` 已包含它。如果应用使用了
> `lifespan`，要用 `with TestClient(app)` 才会触发启动和关闭逻辑。
