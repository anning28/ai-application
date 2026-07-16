# AI 应用开发工程师学习路线（2026版）

> **适用人群**
>
> * 前端开发（React / Vue / RN）
> * 后端开发（Java / Node.js / Go / Python）
> * 希望转型 AI 应用开发（LLM Application Engineer）
> * 希望面试 AI 开发岗位（Agent、RAG、MCP、AI 全栈）

---

# 一、整体学习路线

建议按照下面的路线学习，而不是哪里热门学哪里。

```text
计算机基础
      │
      ▼
Python + Linux + Git
      │
      ▼
后端开发（FastAPI）
      │
      ▼
LLM 基础原理
      │
      ▼
Prompt Engineering
      │
      ▼
Embedding & 向量数据库
      │
      ▼
RAG 检索增强
      │
      ▼
Agent 开发
      │
      ▼
MCP 工具开发
      │
      ▼
LangChain / LangGraph
      │
      ▼
AI Workflow（Dify、n8n）
      │
      ▼
模型部署（Ollama、vLLM）
      │
      ▼
生产环境部署（Docker、K8S、CI/CD）
      │
      ▼
完整 AI 项目开发
```

---

# 二、学习阶段

---

# 第一阶段：Python 基础（1~2 周）

## 学习目标

能够使用 Python 编写后端接口、AI 服务以及自动化脚本。

---

## 需要掌握

### Python 基础

* 数据类型
* 函数
* 类与对象
* 面向对象
* 装饰器
* 生成器
* 上下文管理器
* typing
* dataclass

---

### 常用模块

* requests
* json
* pathlib
* os
* logging
* asyncio

---

### 虚拟环境

* venv
* uv（推荐）
* pip

---

## 学习成果

能够完成：

* 自动化脚本
* 调用 OpenAI API
* 文件读取
* JSON 数据处理

---

## 推荐项目

* 天气查询
* 文件批量处理
* OpenAI Chat Demo

---

## 学习思路

> 不要把 Python 当成一门语言去学习，而是把它当成 AI 开发的工具。
>
> 学会写代码即可，不需要死磕高级语法。

---

# 第二阶段：Linux + Git（1 周）

## 学习目标

能够部署 AI 服务。

---

## Linux

掌握：

```bash
ssh
scp
vim
find
grep
tail
systemctl
journalctl
top
```

---

## Git

掌握：

* clone
* pull
* push
* branch
* merge
* rebase
* revert
* stash
* cherry-pick
* tag

---

## 学习成果

能够：

* 部署项目
* 查看日志
* 排查线上问题

---

## 学习思路

不要背命令。

围绕：

> 写代码 → 提交 → 部署 → 查看日志 → 修复 Bug

每天重复即可。

---

# 第三阶段：FastAPI（1~2 周）

## 学习目标

能够开发 AI API。

---

## 学习内容

* 路由
* Request
* Response
* Pydantic
* Dependency Injection
* Middleware
* JWT
* 文件上传
* Streaming Response
* SSE
* WebSocket

---

## 数据库

至少掌握：

* MySQL
* PostgreSQL
* MongoDB
* Redis

---

## 学习成果

完成：

```
AI Chat API

文件上传 API

聊天记录 API

用户系统
```

---

## 学习思路

不要写博客系统。

直接开发：

> ChatGPT Backend

这是以后所有 Agent 的基础。

---

# 第四阶段：LLM 基础（2 周）

这是 AI 面试必问。

---

## Token

理解：

为什么收费按 Token？

为什么上下文有限？

---

## Embedding

理解：

为什么一句话可以变成向量？

为什么能够计算相似度？

掌握：

* Cosine Similarity
* Dot Product
* Euclidean Distance

---

## Prompt

掌握：

* Zero-shot
* Few-shot
* CoT
* ReAct
* Prompt Template
* Prompt Injection

---

## Function Calling

掌握：

* Tool Calling
* JSON Schema
* Structured Output

---

## Context Window

理解：

为什么：

```
128K

200K

1M
```

越来越重要。

---

## Streaming

理解：

ChatGPT 为什么可以边生成边输出。

学习：

* SSE
* Chunk
* Stream

---

## 学习成果

能够：

调用任意大模型 API。

理解整个推理过程。

---

## 学习思路

不要背概念。

一定自己写：

```
ChatGPT Demo
```

体验 Streaming。

---

# 第五阶段：RAG（2~3 周）

招聘最多。

---

## 学习流程

```
PDF

↓

Loader

↓

Splitter

↓

Embedding

↓

Vector DB

↓

Retriever

↓

LLM

↓

Answer
```

---

## 学习内容

Chunk

Chunk Overlap

TopK

Hybrid Search

Metadata

Reranker

---

## Embedding Model

学习：

* BGE
* GTE
* E5

---

## Reranker

学习：

* BGE-Reranker
* Cohere Rerank

---

## 向量数据库

至少一个：

* Milvus
* Qdrant
* Chroma
* FAISS

理解：

* Collection
* Index
* HNSW
* IVF
* Scalar Filter

---

## 学习成果

完成：

```
PDF 问答系统

企业知识库

合同问答

技术文档问答
```

---

## 学习思路

不要直接学 LangChain。

先手写一个最简单 RAG。

理解：

Embedding

检索

Prompt

再去学框架。

---

# 第六阶段：Agent（2~3 周）

目前招聘最多。

---

## 学习流程

```
LLM

↓

Planning

↓

Tool

↓

Memory

↓

Observation

↓

Action
```

---

## 学习内容

ReAct

Reflection

Plan & Execute

Memory

Task Planning

Multi-Agent

---

## Tool

自己实现：

* 天气
* 搜索
* SQL
* 浏览器
* Python
* Email

---

## 学习成果

完成：

```
AI 助手

旅行规划

智能客服

自动生成日报
```

---

## 学习思路

不要一直聊天。

让 Agent：

> 自动完成任务。

例如：

```
帮我分析 Github Issue

↓

搜索

↓

总结

↓

生成报告
```

---

# 第七阶段：MCP（1 周）

目前 Cursor、Claude Desktop、VSCode 基本都支持。

---

## 学习内容

理解：

* MCP Client
* MCP Server
* Tool
* Resource
* Prompt
* stdio
* HTTP

---

## 推荐项目

自己实现：

* 天气 MCP
* MySQL MCP
* GitHub MCP
* Redis MCP

---

## 学习成果

Agent 可以调用你的工具。

---

## 学习思路

重点不是协议。

重点理解：

> 如何把已有能力封装成一个可被 LLM 调用的工具。

---

# 第八阶段：LangChain / LangGraph（2 周）

---

## LangChain

掌握：

* Prompt
* Chain
* Runnable
* Retriever
* Tool
* Memory

---

## LangGraph

掌握：

* State
* Node
* Edge
* Checkpoint
* Human In Loop

---

## 学习成果

完成：

复杂 Agent。

---

## 学习思路

不要一开始就学 LangChain。

先理解原理。

再学习框架。

---

# 第九阶段：Workflow（1 周）

学习：

* Dify
* n8n
* Flowise
* Coze

---

## 掌握

* Workflow
* Loop
* Condition
* Variable
* HTTP
* Plugin

---

## 学习成果

零代码搭建 Agent。

---

## 学习思路

Workflow 不会替代代码。

它只是：

Agent 编排工具。

---

# 第十阶段：模型部署（1 周）

---

## 本地模型

学习：

* Ollama
* LM Studio

---

## 服务部署

学习：

* vLLM
* SGLang

---

## 理解

GPU

VRAM

GGUF

AWQ

INT4

FP16

---

## 学习成果

本地部署 DeepSeek。

本地部署 Qwen。

---

## 学习思路

不要一开始买 GPU。

先用 Ollama。

---

# 第十一阶段：工程化（持续学习）

---

## Docker

必须掌握。

---

## Kubernetes

了解即可。

---

## CI/CD

学习：

* GitHub Actions
* Jenkins

---

## Web

学习：

* Nginx
* HTTPS
* 域名

---

## 学习成果

AI 项目上线。

---

## 学习思路

一个 AI 项目上线能力，比会十个框架更重要。

---

# 第十二阶段：AI 全栈（持续学习）

如果希望薪资进一步提升，可以补充前端能力。

学习：

* React
* TypeScript
* Next.js
* Markdown
* SSE
* WebSocket
* 文件上传
* 多轮聊天 UI

---

## 推荐项目

完成一个：

ChatGPT Web。

---

# 三、推荐项目路线（由浅入深）

| 阶段 | 项目             | 核心能力                                 |
| -- | -------------- | ------------------------------------ |
| ①  | Chat API       | FastAPI、OpenAI API、流式输出              |
| ②  | AI 对话系统        | 多轮对话、上下文管理                           |
| ③  | PDF 问答         | RAG、Embedding、向量数据库                  |
| ④  | 企业知识库          | RAG 检索优化、重排序                         |
| ⑤  | AI 智能客服        | Agent、Tool Calling                   |
| ⑥  | GitHub Copilot | MCP、GitHub API、代码分析                  |
| ⑦  | AI 办公助手        | 多 Agent、工作流、自动化                      |
| ⑧  | AI 全栈平台        | 前端 + 后端 + Agent + RAG + MCP + Docker |

---

# 四、学习方法建议

## 第一原则：先原理，再框架

不要一开始学习 LangChain、Dify 等框架，而是先理解：

* LLM 是如何工作的
* RAG 为什么需要 Embedding
* Agent 为什么需要 Tool Calling
* MCP 为什么能连接外部系统

只有理解底层原理，学习任何框架都会更加轻松。

---

## 第二原则：边学边做

建议遵循 **"知识点 → Demo → 小项目 → 完整项目"** 的节奏。

例如：

* 学完 Streaming，就实现一个流式聊天 Demo。
* 学完 Embedding，就实现文本相似度检索。
* 学完 RAG，就实现 PDF 智能问答。
* 学完 Agent，就实现一个可以自动完成任务的 AI 助手。

不要只停留在阅读文档或观看视频。

---

## 第三原则：以项目驱动学习

每完成一个阶段，都产出一个可以演示、部署、写进简历的项目。

最终形成自己的 AI 项目集，例如：

* AI Chat
* 企业知识库
* AI 智能客服
* GitHub Copilot
* AI 办公助手
* AI 全栈平台

这些项目不仅能巩固知识，也能成为面试和求职的重要竞争力。

---

# 五、最终能力模型

完成以上学习路线后，应具备以下能力：

* 能独立开发 AI 对话系统
* 能构建企业级 RAG 知识库
* 能开发 Agent 并集成多种工具
* 能实现 MCP Server 与 MCP Client
* 能使用 LangGraph 编排复杂 Agent 流程
* 能部署本地大模型并提供 API 服务
* 能完成 Docker、Nginx、CI/CD 等生产环境部署
* 能独立完成 AI 应用从需求分析、开发、部署到上线的完整流程

> **最终目标：成为一名具备前端、后端、AI 应用开发与工程化能力的 AI 全栈工程师，而不仅仅是一个会调用大模型 API 的开发者。**
