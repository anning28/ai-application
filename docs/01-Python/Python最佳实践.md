# Python 最佳实践

> 学习目标：写出更稳定、更容易维护的 AI 应用 Python 代码。

---

## 一、项目结构

推荐结构：

```text
app/
  main.py
  api/
    chat.py
  core/
    config.py
    logging.py
  schemas/
    chat.py
  services/
    llm.py
    rag.py
  repositories/
    document.py
tests/
  test_chat.py
.env.example
pyproject.toml
README.md
```

原则：

- API 层只处理请求和响应
- Service 层写业务逻辑
- Schema 层定义数据模型
- Core 层放配置、日志、通用组件
- 测试放在 `tests`

---

## 二、配置管理

不要把 API Key 写死在代码里。

```python
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    openai_api_key: str
    model: str = "gpt-4.1"

    model_config = SettingsConfigDict(env_file=".env")


settings = Settings()
```

提供 `.env.example`：

```text
OPENAI_API_KEY=
MODEL=gpt-4.1
```

---

## 三、日志

不要只用 `print`。

```python
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

logger.info("chat request received")
logger.exception("chat request failed")
```

日志至少包含：

- 请求开始
- 请求耗时
- 外部 API 错误
- 关键参数，但不要记录密钥和隐私数据

---

## 四、异常处理

定义业务异常：

```python
class AppError(Exception):
    def __init__(self, message: str, code: str = "APP_ERROR") -> None:
        self.message = message
        self.code = code
        super().__init__(message)
```

不要吞掉异常：

```python
try:
    result = call_model()
except Exception:
    logger.exception("call model failed")
    raise
```

---

## 五、函数设计

好的函数：

- 名字表达意图
- 入参明确
- 返回值明确
- 尽量只做一件事
- 有类型标注

```python
def build_chat_messages(system_prompt: str, user_message: str) -> list[dict[str, str]]:
    return [
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": user_message},
    ]
```

---

## 六、避免魔法值

差：

```python
if score > 0.78:
    return "matched"
```

好：

```python
MATCH_THRESHOLD = 0.78

if score > MATCH_THRESHOLD:
    return "matched"
```

---

## 七、路径处理

推荐使用 `pathlib`。

```python
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent
DATA_DIR = BASE_DIR / "data"

for path in DATA_DIR.glob("*.md"):
    print(path.name)
```

---

## 八、依赖管理

使用 `uv`：

```bash
uv init
uv add fastapi uvicorn pydantic
uv add --dev pytest ruff
uv lock
```

把依赖写入 `pyproject.toml`，不要只在本机临时安装。

---

## 九、代码格式化和检查

推荐：

```bash
uv add --dev ruff
uv run ruff check .
uv run ruff format .
```

统一格式比个人风格更重要。

---

## 十、测试

用 `pytest` 写最小测试。

```python
def build_prompt(question: str) -> str:
    return f"请回答：{question}"


def test_build_prompt() -> None:
    assert build_prompt("RAG") == "请回答：RAG"
```

AI 应用尤其要测试：

- Prompt 输出格式
- JSON 解析
- 文档切分
- 检索结果
- 工具参数校验

---

## 十一、外部 API 调用

必须考虑：

- 超时
- 重试
- 限流
- 错误码
- 成本
- 日志脱敏

```python
import httpx


async def fetch(url: str) -> dict:
    timeout = httpx.Timeout(10.0)
    async with httpx.AsyncClient(timeout=timeout) as client:
        response = await client.get(url)
        response.raise_for_status()
        return response.json()
```

---

## 十二、安全

不要：

- 在日志中打印 API Key
- 把 `.env` 提交到仓库
- 让 Agent 随意访问任意目录
- 直接执行模型生成的命令
- 相信模型输出一定合法

应该：

- 使用 `.env.example`
- 做参数校验
- 限制工具权限
- 对文件路径做白名单控制
- 对模型输出做 Pydantic 校验

---

## 十三、AI 应用工程原则

- 能用普通代码解决的，不要交给模型
- 模型输出必须校验
- Prompt 要版本化
- RAG 要有评估集
- Agent 要有最大步数
- 流式接口要处理断开
- 所有外部调用都要有超时

---

## 十四、阶段练习

1. 整理一个 FastAPI 项目目录结构。
2. 增加 `.env.example`。
3. 用 logging 替换 print。
4. 给外部 HTTP 请求添加超时。
5. 为 Prompt JSON 解析写一个单元测试。
