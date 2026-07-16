# Python typing

> 学习目标：用类型标注提升代码可读性、可维护性和 AI 应用接口稳定性。

---

## 一、为什么 AI 应用需要类型标注

AI 应用里有大量结构化数据：

- Chat Message
- Tool 参数
- Tool 返回值
- RAG 文档片段
- API 请求体
- 模型结构化输出

类型标注可以让这些结构更清晰，减少字段写错、返回值混乱和后续维护成本。

---

## 二、基础类型

```python
def add(a: int, b: int) -> int:
    return a + b


name: str = "AI"
score: float = 0.95
enabled: bool = True
```

---

## 三、容器类型

```python
def get_names() -> list[str]:
    return ["Alice", "Bob"]


def get_scores() -> dict[str, float]:
    return {"accuracy": 0.9}


def get_point() -> tuple[int, int]:
    return (1, 2)
```

Python 3.10+ 推荐使用 `list[str]`，不用再写 `List[str]`。

---

## 四、可选值

```python
def find_user(user_id: str) -> dict[str, str] | None:
    if user_id == "1":
        return {"name": "Tom"}
    return None
```

处理可选值时要先判断：

```python
user = find_user("2")
if user is None:
    print("not found")
else:
    print(user["name"])
```

---

## 五、Literal

`Literal` 用于限制固定取值。

```python
from typing import Literal

Role = Literal["system", "user", "assistant", "tool"]


def build_message(role: Role, content: str) -> dict[str, str]:
    return {"role": role, "content": content}
```

适合：

- 消息角色
- 任务类型
- 模型名称白名单
- 工具状态

---

## 六、TypedDict

`TypedDict` 用于描述字典结构。

```python
from typing import Literal, TypedDict


class ChatMessage(TypedDict):
    role: Literal["system", "user", "assistant"]
    content: str


messages: list[ChatMessage] = [
    {"role": "user", "content": "你好"}
]
```

适合描述简单 JSON 数据。如果需要运行时校验，优先使用 Pydantic。

---

## 七、Protocol

`Protocol` 用于描述“只要有这些方法就可以”。

```python
from typing import Protocol


class LLMClient(Protocol):
    def chat(self, messages: list[dict[str, str]]) -> str:
        ...


def ask(client: LLMClient, question: str) -> str:
    return client.chat([{"role": "user", "content": question}])
```

适合做依赖抽象：

- LLM Client
- Retriever
- Vector Store
- Tool

---

## 八、Callable

```python
from collections.abc import Callable


def run_task(callback: Callable[[str], str]) -> str:
    return callback("hello")
```

适合标注：

- 回调函数
- 装饰器
- 数据处理函数
- 路由分发函数

---

## 九、泛型

泛型用于保留输入和输出之间的类型关系。

```python
from typing import TypeVar

T = TypeVar("T")


def first(items: list[T]) -> T:
    return items[0]
```

业务代码里不需要过度使用泛型，能读懂常见写法即可。

---

## 十、类型别名

```python
Message = dict[str, str]
Messages = list[Message]


def chat(messages: Messages) -> str:
    return "ok"
```

类型别名可以减少重复，让函数签名更清楚。

---

## 十一、AI 应用示例

```python
from typing import Literal, TypedDict


class ToolCall(TypedDict):
    name: str
    arguments: dict[str, object]


class DocumentChunk(TypedDict):
    text: str
    source: str
    score: float


AnswerType = Literal["normal", "no_context", "tool_required"]


def build_answer(answer_type: AnswerType, content: str) -> dict[str, str]:
    return {
        "type": answer_type,
        "content": content,
    }
```

---

## 十二、实践建议

- 函数入参和返回值尽量写类型
- 复杂 JSON 使用 Pydantic 或 TypedDict
- 不要为了炫技写复杂泛型
- 类型标注不能代替运行时校验
- 对外 API 优先使用 Pydantic

---

## 十三、阶段练习

1. 给一个 Chat API Client 补全类型标注。
2. 用 `TypedDict` 定义 Chat Message。
3. 用 `Literal` 限制 role 只能是 `system`、`user`、`assistant`。
4. 用 `Protocol` 定义一个 Retriever 接口。
5. 写一个函数，输入 `list[DocumentChunk]`，返回最高分片段。
