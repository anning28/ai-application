# asyncio

> 学习目标：理解 Python 异步编程，能够编写并发请求、流式响应和 FastAPI 异步接口。

---

## 一、为什么需要 asyncio

AI 应用经常遇到 I/O 等待：

- 调用模型 API
- 调用 Embedding API
- 查询数据库
- 访问向量数据库
- 下载网页
- 文件上传和读取

异步编程可以在等待一个请求返回时，继续处理其他任务，提高吞吐量。

---

## 二、async 和 await

```python
import asyncio


async def say_hello() -> str:
    await asyncio.sleep(1)
    return "hello"


async def main() -> None:
    result = await say_hello()
    print(result)


asyncio.run(main())
```

`async def` 定义协程函数，`await` 等待异步操作完成。

---

## 三、并发执行

```python
import asyncio


async def fetch(name: str) -> str:
    await asyncio.sleep(1)
    return f"result: {name}"


async def main() -> None:
    results = await asyncio.gather(
        fetch("a"),
        fetch("b"),
        fetch("c"),
    )
    print(results)


asyncio.run(main())
```

`gather` 可以并发执行多个协程。上面三个任务总耗时约 1 秒，而不是 3 秒。

---

## 四、创建任务

```python
async def main() -> None:
    task = asyncio.create_task(fetch("job"))
    print("do something else")
    result = await task
    print(result)
```

`create_task` 会把协程交给事件循环调度。

---

## 五、超时控制

```python
async def main() -> None:
    try:
        result = await asyncio.wait_for(fetch("slow"), timeout=0.5)
        print(result)
    except TimeoutError:
        print("timeout")
```

AI API 必须设置超时，否则服务可能被慢请求拖住。

---

## 六、异常处理

```python
async def call_api(name: str) -> str:
    if name == "bad":
        raise RuntimeError("api failed")
    return name


async def main() -> None:
    results = await asyncio.gather(
        call_api("a"),
        call_api("bad"),
        return_exceptions=True,
    )
    print(results)
```

`return_exceptions=True` 可以让一个任务失败时不影响其他任务完成。

---

## 七、限制并发

批量调用模型或 Embedding API 时，要限制并发，避免触发限流。

```python
import asyncio

semaphore = asyncio.Semaphore(3)


async def safe_fetch(name: str) -> str:
    async with semaphore:
        await asyncio.sleep(1)
        return name
```

---

## 八、异步生成器

异步生成器适合流式输出。

```python
import asyncio
from collections.abc import AsyncIterator


async def stream_answer() -> AsyncIterator[str]:
    for chunk in ["你", "好", "！"]:
        await asyncio.sleep(0.1)
        yield chunk
```

FastAPI SSE、WebSocket 和 Streaming Response 都会用到类似思想。

---

## 九、同步与异步不要混用错

错误示例：

```python
async def handler() -> str:
    import time

    time.sleep(5)
    return "ok"
```

`time.sleep` 会阻塞整个事件循环。异步函数里应使用：

```python
await asyncio.sleep(5)
```

调用 HTTP 接口时，同步场景可用 `requests`，异步场景推荐 `httpx.AsyncClient`。

---

## 十、FastAPI 中的异步接口

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/health")
async def health() -> dict[str, str]:
    return {"status": "ok"}
```

接口内部如果要调用异步模型客户端，就使用 `await`。

---

## 十一、AI 应用示例：并发处理 Embedding

```python
import asyncio


async def embed(text: str) -> list[float]:
    await asyncio.sleep(0.1)
    return [0.1, 0.2, 0.3]


async def embed_documents(texts: list[str]) -> list[list[float]]:
    return await asyncio.gather(*(embed(text) for text in texts))
```

---

## 十二、实践建议

- I/O 密集任务适合异步
- CPU 密集任务不适合直接用 asyncio
- 所有外部请求都要设置超时
- 批量请求要限制并发
- FastAPI 项目里尽量使用异步数据库和异步 HTTP 客户端

---

## 十三、阶段练习

1. 写 3 个异步任务，并用 `gather` 并发执行。
2. 给异步请求添加超时控制。
3. 使用 `Semaphore` 限制并发数量为 2。
4. 写一个异步生成器，逐字输出一句话。
5. 在 FastAPI 中写一个异步 `/chat` 接口。
