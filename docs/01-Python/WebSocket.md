# WebSocket

> 学习目标：理解 WebSocket，并用 FastAPI 实现双向实时 AI 对话。

---

## 一、WebSocket 是什么

WebSocket 是一种长连接协议，客户端和服务器可以互相发送消息。

适合场景：

- 实时 AI 对话
- 多人协作
- 实时任务状态
- 前端持续发送语音或事件
- 服务器持续推送模型输出

和 SSE 的区别：

- SSE：服务器到客户端，单向，简单
- WebSocket：双向通信，更灵活

---

## 二、FastAPI 基础示例

```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect

app = FastAPI()


@app.websocket("/ws")
async def websocket_endpoint(websocket: WebSocket):
    await websocket.accept()
    try:
        while True:
            message = await websocket.receive_text()
            await websocket.send_text(f"AI: {message}")
    except WebSocketDisconnect:
        print("client disconnected")
```

---

## 三、前端连接

```javascript
const ws = new WebSocket("ws://127.0.0.1:8000/ws");

ws.onopen = () => {
  ws.send("你好");
};

ws.onmessage = (event) => {
  console.log(event.data);
};

ws.onclose = () => {
  console.log("closed");
};
```

---

## 四、发送 JSON

后端：

```python
@app.websocket("/ws/chat")
async def chat_ws(websocket: WebSocket):
    await websocket.accept()
    while True:
        data = await websocket.receive_json()
        message = data["message"]
        await websocket.send_json({
            "type": "message",
            "content": f"AI: {message}",
        })
```

前端：

```javascript
ws.send(JSON.stringify({message: "什么是 RAG？"}));
```

---

## 五、流式返回

```python
import asyncio


@app.websocket("/ws/stream")
async def stream_ws(websocket: WebSocket):
    await websocket.accept()
    while True:
        data = await websocket.receive_json()
        message = data["message"]

        for chunk in ["AI", " 正在", " 回复: ", message]:
            await asyncio.sleep(0.2)
            await websocket.send_json({
                "type": "chunk",
                "content": chunk,
            })

        await websocket.send_json({"type": "done"})
```

---

## 六、连接管理

如果要管理多个客户端，可以封装连接管理器。

```python
class ConnectionManager:
    def __init__(self) -> None:
        self.active_connections: list[WebSocket] = []

    async def connect(self, websocket: WebSocket) -> None:
        await websocket.accept()
        self.active_connections.append(websocket)

    def disconnect(self, websocket: WebSocket) -> None:
        self.active_connections.remove(websocket)

    async def broadcast(self, message: str) -> None:
        for connection in self.active_connections:
            await connection.send_text(message)
```

---

## 七、错误处理

```python
@app.websocket("/ws/safe")
async def safe_ws(websocket: WebSocket):
    await websocket.accept()
    try:
        while True:
            data = await websocket.receive_json()
            if "message" not in data:
                await websocket.send_json({
                    "type": "error",
                    "message": "message is required",
                })
                continue
            await websocket.send_json({"type": "message", "content": data["message"]})
    except WebSocketDisconnect:
        print("client disconnected")
```

---

## 八、鉴权

WebSocket 不能像普通接口一样简单依赖所有 HTTP 机制，常见方式：

- 连接 URL 携带 token
- 首条消息发送 token
- 使用 Cookie
- 网关层统一鉴权

示例：

```python
@app.websocket("/ws")
async def ws(websocket: WebSocket, token: str):
    if token != "secret":
        await websocket.close(code=1008)
        return
    await websocket.accept()
```

---

## 九、实践建议

- 消息统一使用 JSON
- 每条消息包含 `type`
- 处理断开连接
- 控制单连接并发任务
- 对输入做校验
- 需要简单流式输出时优先考虑 SSE

---

## 十、阶段练习

1. 创建 `/ws`，收到文本后原样返回。
2. 创建 `/ws/chat`，接收 JSON 并返回 JSON。
3. 实现逐字流式输出。
4. 增加错误消息格式。
5. 增加简单 token 校验。
