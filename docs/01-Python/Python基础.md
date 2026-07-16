# Python 基础

> 学习目标：能读懂常见 Python 代码，并能写脚本处理文件、JSON、HTTP 请求和 AI API 调用。

---

## 一、变量与数据类型

Python 是动态类型语言，变量不需要提前声明类型。

```python
name = "AI 应用开发"
count = 3
price = 19.9
enabled = True
items = ["Python", "FastAPI", "LLM"]
```

常用类型：

- `str`：字符串
- `int`：整数
- `float`：浮点数
- `bool`：布尔值
- `list`：列表
- `dict`：字典
- `tuple`：元组
- `set`：集合
- `None`：空值

---

## 二、字符串

```python
name = "Python"
message = f"Hello, {name}"

text = "  AI Application  "
print(text.strip())
print(text.lower())
print(text.replace("AI", "LLM"))
```

AI 应用中常见字符串场景：

- 拼接 Prompt
- 清洗用户输入
- 解析模型输出
- 处理文档文本

---

## 三、列表

```python
models = ["gpt-4.1", "gpt-4o", "qwen"]

models.append("deepseek")
models.remove("qwen")

for model in models:
    print(model)
```

常用操作：

```python
numbers = [1, 2, 3, 4]

print(numbers[0])
print(numbers[-1])
print(numbers[1:3])
print(len(numbers))
```

列表推导式：

```python
names = ["alice", "bob", "tom"]
upper_names = [name.upper() for name in names]
```

---

## 四、字典

字典是 AI 应用里最常见的数据结构，因为 API 请求和 JSON 都大量使用它。

```python
message = {
    "role": "user",
    "content": "什么是 RAG？",
}

print(message["role"])
print(message.get("content"))
```

遍历字典：

```python
user = {"name": "Tom", "age": 20}

for key, value in user.items():
    print(key, value)
```

---

## 五、条件判断

```python
score = 85

if score >= 90:
    print("优秀")
elif score >= 60:
    print("及格")
else:
    print("不及格")
```

常见判断：

```python
if not user_input:
    print("请输入内容")

if "error" in result:
    print(result["error"])
```

---

## 六、循环

```python
for i in range(5):
    print(i)

items = ["a", "b", "c"]
for index, item in enumerate(items):
    print(index, item)
```

`while` 适合不确定循环次数的场景：

```python
while True:
    text = input("You: ")
    if text == "exit":
        break
    print("AI:", text)
```

---

## 七、函数

函数用于封装可复用逻辑。

```python
def build_prompt(question: str) -> str:
    return f"请回答下面的问题：{question}"


prompt = build_prompt("什么是 Token？")
```

默认参数：

```python
def chat(message: str, model: str = "gpt-4.1") -> dict:
    return {"model": model, "message": message}
```

---

## 八、异常处理

```python
try:
    value = int("abc")
except ValueError as exc:
    print("转换失败", exc)
finally:
    print("结束")
```

AI 应用中必须处理：

- 网络请求失败
- API Key 错误
- 模型返回格式不正确
- 文件不存在
- JSON 解析失败

---

## 九、文件读写

推荐使用 `pathlib`。

```python
from pathlib import Path

path = Path("data/input.txt")
text = path.read_text(encoding="utf-8")

output = Path("data/output.txt")
output.write_text(text.upper(), encoding="utf-8")
```

读取多行：

```python
for line in path.read_text(encoding="utf-8").splitlines():
    print(line)
```

---

## 十、JSON 处理

```python
import json
from pathlib import Path

data = {
    "messages": [
        {"role": "user", "content": "你好"}
    ]
}

text = json.dumps(data, ensure_ascii=False, indent=2)
Path("messages.json").write_text(text, encoding="utf-8")

loaded = json.loads(Path("messages.json").read_text(encoding="utf-8"))
print(loaded["messages"][0]["content"])
```

---

## 十一、模块与包

一个 `.py` 文件就是一个模块。

```python
# utils.py
def add(a: int, b: int) -> int:
    return a + b
```

```python
# main.py
from utils import add

print(add(1, 2))
```

常见项目结构：

```text
app/
  main.py
  config.py
  services/
    llm.py
  schemas/
    chat.py
```

---

## 十二、虚拟环境

使用 `uv`：

```bash
uv init
uv add requests fastapi uvicorn
uv run python main.py
```

使用 `venv`：

```bash
python -m venv .venv
source .venv/bin/activate
pip install requests
```

---

## 十三、阶段练习

1. 写一个脚本，读取 `questions.json`，逐条打印问题。
2. 写一个函数，把用户问题包装成 OpenAI messages 格式。
3. 写一个命令行程序，输入 `exit` 时退出，否则回显输入内容。
4. 写一个脚本，扫描目录下所有 `.md` 文件并统计总字数。

---

## 十四、掌握标准

你不需要背所有语法，但应该能做到：

- 能读懂基础 Python 代码
- 能处理 list 和 dict
- 能读写文件
- 能处理 JSON
- 能封装函数
- 能看懂报错并定位问题
