# Pydantic

> 学习目标：使用 Pydantic 定义 API 请求、响应和配置模型，让 AI 应用的数据结构稳定可校验。

---

## 一、Pydantic 解决什么问题

在 AI 应用中，经常需要处理外部输入：

- 用户请求
- 模型输出
- 工具参数
- RAG 文档元数据
- 配置文件

Pydantic 可以把这些数据校验成明确结构，避免字段缺失、类型错误和格式不稳定。

---

## 二、BaseModel

```python
from pydantic import BaseModel


class ChatRequest(BaseModel):
    message: str
    model: str = "gpt-4.1"
    stream: bool = False


request = ChatRequest(message="你好")
print(request.model_dump())
```

---

## 三、字段约束

```python
from pydantic import BaseModel, Field


class ChatRequest(BaseModel):
    message: str = Field(min_length=1, max_length=4000)
    temperature: float = Field(default=0.7, ge=0, le=2)
    top_k: int = Field(default=5, ge=1, le=20)
```

常用约束：

- `min_length`
- `max_length`
- `ge`
- `gt`
- `le`
- `lt`
- `description`

---

## 四、嵌套模型

```python
from typing import Literal
from pydantic import BaseModel


class Message(BaseModel):
    role: Literal["system", "user", "assistant"]
    content: str


class ChatRequest(BaseModel):
    messages: list[Message]
    model: str = "gpt-4.1"
```

嵌套模型非常适合描述 Chat API。

---

## 五、响应模型

```python
from pydantic import BaseModel


class ChatResponse(BaseModel):
    answer: str
    model: str
    usage_tokens: int | None = None
```

FastAPI 会根据响应模型生成接口文档，并过滤多余字段。

---

## 六、字段校验

Pydantic v2 使用 `field_validator`。

```python
from pydantic import BaseModel, field_validator


class ChatRequest(BaseModel):
    message: str

    @field_validator("message")
    @classmethod
    def message_not_blank(cls, value: str) -> str:
        if not value.strip():
            raise ValueError("message cannot be blank")
        return value
```

---

## 七、模型级校验

```python
from pydantic import BaseModel, model_validator


class SearchRequest(BaseModel):
    query: str | None = None
    document_id: str | None = None

    @model_validator(mode="after")
    def query_or_document_required(self):
        if not self.query and not self.document_id:
            raise ValueError("query or document_id is required")
        return self
```

---

## 八、序列化

```python
request = ChatRequest(message="你好")

data = request.model_dump()
json_text = request.model_dump_json()
```

常见参数：

```python
request.model_dump(exclude_none=True)
request.model_dump(exclude={"stream"})
```

---

## 九、配置管理

安装：

```bash
uv add pydantic-settings
```

示例：

```python
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    openai_api_key: str
    model: str = "gpt-4.1"

    model_config = SettingsConfigDict(env_file=".env")


settings = Settings()
```

`.env`：

```text
OPENAI_API_KEY=sk-xxx
MODEL=gpt-4.1
```

---

## 十、AI 应用示例：工具参数

```python
from pydantic import BaseModel, Field


class WeatherToolArgs(BaseModel):
    city: str = Field(description="城市名称")
    unit: str = Field(default="celsius", pattern="^(celsius|fahrenheit)$")


def weather_tool(args: WeatherToolArgs) -> dict[str, str]:
    return {
        "city": args.city,
        "weather": "sunny",
    }
```

---

## 十一、AI 应用示例：RAG 片段

```python
from pydantic import BaseModel


class DocumentChunk(BaseModel):
    text: str
    source: str
    page: int | None = None
    score: float | None = None
```

---

## 十二、实践建议

- API 入参和响应优先使用 Pydantic
- 内部简单数据结构可用 dataclass
- 对模型输出做二次校验
- 不要直接相信前端传入字段
- 对外接口尽量有明确响应模型

---

## 十三、阶段练习

1. 定义 `ChatRequest` 和 `ChatResponse`。
2. 给 `message` 添加非空校验。
3. 定义 `DocumentChunk` 模型。
4. 用 `BaseSettings` 读取 `.env` 配置。
5. 定义一个工具参数模型，并校验字段范围。
