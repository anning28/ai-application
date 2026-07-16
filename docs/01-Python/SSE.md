# SSE

> 学习目标：理解 Server-Sent Events，并用 FastAPI 实现 AI 流式输出接口。

---

## 一、SSE 是什么

SSE，全称 Server-Sent Events，是一种服务器向浏览器持续推送文本事件的协议。

适合场景：

- AI Chat 流式输出
- 任务进度推送
- 日志实时展示
- 状态通知

SSE 是单向通信：服务器推送给客户端。客户端如果也要频繁发送消息，通常使用 WebSocket。

---

## 二、SSE 数据格式

基本格式：

```text
data: hello

data: world

```

每条消息以空行结尾。

带事件名：

```text
event: message
data: hello

event: done
data: [DONE]

```

---

## 三、FastAPI 实现 SSE

```python
import asyncio
from collections.abc import AsyncIterator
from fastapi import FastAPI
from fastapi.responses import StreamingResponse

app = FastAPI()


async def event_stream() -> AsyncIterator[str]:
    for chunk in ["你", "好", "！"]:
        await asyncio.sleep(0.2)
        yield f"data: {chunk}\n\n"


@app.get("/sse")
async def sse():
    return StreamingResponse(event_stream(), media_type="text/event-stream")
```

---

## 四、前端接收 SSE

```javascript
const eventSource = new EventSource("/sse");

eventSource.onmessage = (event) => {
  console.log(event.data);
};

eventSource.onerror = () => {
  eventSource.close();
};
```

---

## 五、Chat 流式接口

```python
from pydantic import BaseModel


class ChatRequest(BaseModel):
    message: str


async def chat_stream(message: str) -> AsyncIterator[str]:
    for chunk in ["AI", " 正在", " 回复"]:
        await asyncio.sleep(0.2)
        yield f"data: {chunk}\n\n"
    yield "event: done\ndata: [DONE]\n\n"


@app.post("/chat/stream")
async def stream_chat(request: ChatRequest):
    return StreamingResponse(
        chat_stream(request.message),
        media_type="text/event-stream",
    )
```

注意：浏览器原生 `EventSource` 只支持 GET。如果要用 POST SSE，可以用 `fetch` 读取流，或改成 GET 携带参数。

---

## 六、使用 fetch 读取 POST 流

```javascript
const response = await fetch("/chat/stream", {
  method: "POST",
  headers: {"Content-Type": "application/json"},
  body: JSON.stringify({message: "你好"})
});

const reader = response.body.getReader();
const decoder = new TextDecoder();

while (true) {
  const {done, value} = await reader.read();
  if (done) break;
  console.log(decoder.decode(value));
}
```

---

## 七、心跳

长连接可能被代理或网关断开，可以定期发送心跳。

```python
async def event_stream() -> AsyncIterator[str]:
    while True:
        await asyncio.sleep(15)
        yield ": ping\n\n"
```

以冒号开头的是 SSE 注释，客户端不会当成消息处理。

---

## 八、错误事件

```python
async def chat_stream(message: str) -> AsyncIterator[str]:
    try:
        yield "data: start\n\n"
        raise RuntimeError("model error")
    except Exception as exc:
        yield f"event: error\ndata: {str(exc)}\n\n"
```

生产环境不要直接暴露内部异常细节。

---

## 九、实践建议

- `media_type` 使用 `text/event-stream`
- 每条消息以 `\n\n` 结尾
- 生产环境要处理客户端断开
- 需要双向通信时使用 WebSocket
- Nginx 代理 SSE 时要关闭响应缓冲

---

## 十、阶段练习

1. 写一个 `/sse` 接口，每秒推送一个数字。
2. 写一个 `/chat/stream` 接口，逐字返回回答。
3. 前端用 `EventSource` 接收 GET SSE。
4. 前端用 `fetch` 接收 POST 流。
5. 给 SSE 增加 `done` 事件。
