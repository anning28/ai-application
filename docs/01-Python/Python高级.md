# Python 高级

> 学习目标：掌握 AI 应用开发中真正常用的 Python 进阶能力，包括装饰器、生成器、上下文管理器、面向对象和 dataclass。

---

## 一、面向对象

类用于把数据和行为组织在一起。

```python
class ChatClient:
    def __init__(self, api_key: str, model: str) -> None:
        self.api_key = api_key
        self.model = model

    def chat(self, message: str) -> str:
        return f"[{self.model}] {message}"


client = ChatClient(api_key="sk-xxx", model="gpt-4.1")
print(client.chat("你好"))
```

适合封装：

- LLM Client
- Vector Store
- Document Loader
- Agent Tool
- 配置对象

---

## 二、继承与组合

继承表示“是一种”。

```python
class BaseTool:
    name = "base"

    def run(self, query: str) -> str:
        raise NotImplementedError


class SearchTool(BaseTool):
    name = "search"

    def run(self, query: str) -> str:
        return f"search: {query}"
```

组合表示“拥有一个”，工程中更常用。

```python
class RagService:
    def __init__(self, retriever, llm_client) -> None:
        self.retriever = retriever
        self.llm_client = llm_client
```

---

## 三、装饰器

装饰器用于在不修改原函数的情况下增强行为。

```python
import time
from collections.abc import Callable


def timer(func: Callable) -> Callable:
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        cost = time.time() - start
        print(f"{func.__name__} cost {cost:.2f}s")
        return result

    return wrapper


@timer
def generate_answer(question: str) -> str:
    return f"answer: {question}"
```

常见用途：

- 记录耗时
- 记录日志
- 权限校验
- 缓存
- 重试

---

## 四、生成器

生成器适合处理大量数据或流式数据。

```python
def read_lines(path: str):
    with open(path, "r", encoding="utf-8") as file:
        for line in file:
            yield line.strip()
```

模拟流式输出：

```python
def stream_text(text: str):
    for char in text:
        yield char


for chunk in stream_text("hello"):
    print(chunk)
```

AI 应用场景：

- 流式模型输出
- 大文件逐行读取
- 批量文档处理
- SSE 响应

---

## 五、上下文管理器

上下文管理器用于自动管理资源。

```python
with open("data.txt", "r", encoding="utf-8") as file:
    text = file.read()
```

自定义上下文管理器：

```python
from contextlib import contextmanager


@contextmanager
def span(name: str):
    print(f"start {name}")
    try:
        yield
    finally:
        print(f"end {name}")


with span("llm-call"):
    print("calling model")
```

适合管理：

- 文件
- 数据库连接
- 临时目录
- 日志追踪
- 请求生命周期

---

## 六、dataclass

`dataclass` 适合定义轻量数据对象。

```python
from dataclasses import dataclass


@dataclass
class ChatMessage:
    role: str
    content: str


message = ChatMessage(role="user", content="你好")
print(message.content)
```

默认值：

```python
@dataclass
class ChatOptions:
    model: str = "gpt-4.1"
    temperature: float = 0.7
    stream: bool = False
```

注意：API 入参校验优先使用 Pydantic，内部简单数据结构可以使用 dataclass。

---

## 七、列表、字典和集合推导式

```python
numbers = [1, 2, 3]
squares = [item * item for item in numbers]

user = {"name": "Tom", "age": 20}
cleaned = {key: value for key, value in user.items() if value is not None}

tags = ["AI", "AI", "RAG"]
unique_tags = {tag.lower() for tag in tags}
```

---

## 八、可迭代对象

能被 `for` 循环遍历的对象就是可迭代对象。

```python
from collections.abc import Iterable


def print_items(items: Iterable[str]) -> None:
    for item in items:
        print(item)
```

在 RAG 中，文档列表、Chunk 列表、流式 token 都可以理解为可迭代对象。

---

## 九、闭包

闭包可以让内部函数记住外部变量。

```python
def build_prefixer(prefix: str):
    def add_prefix(text: str) -> str:
        return f"{prefix}{text}"

    return add_prefix


system_prefix = build_prefixer("[system] ")
print(system_prefix("hello"))
```

装饰器本质上经常使用闭包。

---

## 十、阶段练习

1. 写一个 `@timer` 装饰器，统计函数耗时。
2. 写一个生成器，逐行读取 Markdown 文件。
3. 用 dataclass 定义 `DocumentChunk`，包含 `text`、`source`、`index`。
4. 写一个 `BaseTool` 和 `WeatherTool`。
5. 写一个上下文管理器，打印任务开始和结束日志。

---

## 十一、掌握标准

你应该能够：

- 用类封装一组相关逻辑
- 看懂和编写简单装饰器
- 用生成器处理流式数据
- 用上下文管理器管理资源
- 在 dataclass 和 Pydantic 之间做基本选择
