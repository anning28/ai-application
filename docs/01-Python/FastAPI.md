# FastAPI

> 学习目标：用 FastAPI 开发 AI 应用后端接口，支持普通响应、流式响应、文件上传和参数校验。

---

## 一、安装与启动

```bash
uv add fastapi uvicorn
uvicorn main:app --reload
```

`main.py`：

```python
from fastapi import FastAPI

app = FastAPI(title="AI Application API")


@app.get("/health")
async def health() -> dict[str, str]:
    return {"status": "ok"}
```

访问：

- 接口文档：`http://127.0.0.1:8000/docs`
- 健康检查：`http://127.0.0.1:8000/health`

---

## 二、路径参数

```python
@app.get("/documents/{document_id}")
async def get_document(document_id: str) -> dict[str, str]:
    return {"document_id": document_id}
```

---

## 三、查询参数

```python
@app.get("/search")
async def search(q: str, top_k: int = 5) -> dict[str, object]:
    return {"query": q, "top_k": top_k}
```

请求：

```text
GET /search?q=RAG&top_k=3
```

---

## 四、请求体

```python
from pydantic import BaseModel


class ChatRequest(BaseModel):
    message: str
    model: str = "gpt-4.1"


@app.post("/chat")
async def chat(request: ChatRequest) -> dict[str, str]:
    return {"answer": f"你说的是：{request.message}"}
```

---

## 五、响应模型

```python
class ChatResponse(BaseModel):
    answer: str
    model: str


@app.post("/chat", response_model=ChatResponse)
async def chat(request: ChatRequest) -> ChatResponse:
    return ChatResponse(answer="hello", model=request.model)
```

---

## 六、状态码和异常

```python
from fastapi import HTTPException


@app.get("/documents/{document_id}")
async def get_document(document_id: str) -> dict[str, str]:
    if document_id != "1":
        raise HTTPException(status_code=404, detail="document not found")
    return {"id": document_id, "title": "demo"}
```

---

## 七、依赖注入

```python
from typing import Annotated
from fastapi import Depends


def get_api_key() -> str:
    return "sk-xxx"


@app.post("/chat")
async def chat(
    request: ChatRequest,
    api_key: Annotated[str, Depends(get_api_key)],
) -> ChatResponse:
    return ChatResponse(answer="ok", model=request.model)
```

适合注入：

- 配置
- 数据库连接
- LLM Client
- 当前用户
- 权限检查

---

## 八、中间件

```python
import time
from fastapi import Request


@app.middleware("http")
async def log_requests(request: Request, call_next):
    start = time.time()
    response = await call_next(request)
    cost = time.time() - start
    print(f"{request.method} {request.url.path} {cost:.2f}s")
    return response
```

常见用途：

- 记录请求日志
- 统计耗时
- CORS
- Trace ID
- 鉴权

---

## 九、文件上传

```python
from fastapi import File, UploadFile


@app.post("/upload")
async def upload(file: UploadFile = File(...)) -> dict[str, object]:
    content = await file.read()
    return {
        "filename": file.filename,
        "size": len(content),
    }
```

安装文件上传依赖：

```bash
uv add python-multipart
```

---

## 十、流式响应

```python
import asyncio
from collections.abc import AsyncIterator
from fastapi.responses import StreamingResponse


async def fake_stream() -> AsyncIterator[str]:
    for chunk in ["你", "好", "！"]:
        await asyncio.sleep(0.2)
        yield chunk


@app.get("/stream")
async def stream():
    return StreamingResponse(fake_stream(), media_type="text/plain")
```

---

## 十一、项目结构

```text
app/
  main.py
  api/
    chat.py
    documents.py
  core/
    config.py
  schemas/
    chat.py
  services/
    llm.py
    rag.py
```

`main.py` 只负责创建 app 和注册路由，业务逻辑放到 `services`。

---

## 十二、AI Chat API 示例

```python
from fastapi import FastAPI
from pydantic import BaseModel, Field

app = FastAPI()


class ChatRequest(BaseModel):
    message: str = Field(min_length=1)


class ChatResponse(BaseModel):
    answer: str


@app.post("/chat", response_model=ChatResponse)
async def chat(request: ChatRequest) -> ChatResponse:
    return ChatResponse(answer=f"AI: {request.message}")
```

---

## 十三、实践建议

- 每个接口都定义请求和响应模型
- 对外错误格式保持统一
- 耗时接口设置超时
- 流式接口要处理客户端断开
- 不要把所有代码写在 `main.py`

---

## 十四、阶段练习

1. 创建 `/health` 接口。
2. 创建 `/chat` 接口，接收 `message` 并返回 `answer`。
3. 给 `/chat` 添加 Pydantic 参数校验。
4. 创建 `/chat/stream` 流式接口。
5. 创建 `/upload` 接口，上传文档并返回文件大小。
