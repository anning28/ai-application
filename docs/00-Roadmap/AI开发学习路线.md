# AI 应用开发学习路线

> 目标：从普通软件开发者，成长为能够独立设计、开发、部署 AI 应用的工程师。

AI 应用开发不是单纯“会调模型 API”，而是把大模型能力接入真实业务系统。完整能力包括后端工程、LLM 基础、Prompt、RAG、Agent、工具调用、工作流、部署和项目交付。

---

## 一、学习总览

```text
Python 基础
  -> Linux + Git
  -> FastAPI 后端开发
  -> LLM 基础
  -> Prompt Engineering
  -> Embedding + 向量数据库
  -> RAG
  -> Function Calling / Tool Use
  -> Agent
  -> MCP
  -> LangChain / LangGraph
  -> AI Workflow
  -> 模型部署
  -> 生产环境部署
  -> 完整项目
```

学习顺序不要频繁跳跃。AI 应用工程的难点通常不在“知道一个新概念”，而在能否把多个模块稳定串起来。

---

## 二、阶段 1：Python 基础

### 学习目标

能够用 Python 编写脚本、后端接口、数据处理逻辑和 AI API 调用代码。

### 必学内容

- 基础语法：变量、数据类型、条件、循环、函数
- 常用结构：list、dict、tuple、set
- 函数进阶：默认参数、可变参数、lambda、闭包
- 面向对象：类、实例、继承、组合
- Python 高级：装饰器、生成器、上下文管理器
- 类型标注：`typing`、`TypedDict`、`Protocol`
- 常用库：`json`、`pathlib`、`logging`、`requests`、`asyncio`
- 项目环境：`venv`、`uv`、`pip`

### 阶段成果

- 能写一个命令行脚本
- 能读取文件并处理 JSON
- 能调用 OpenAI 或兼容模型 API
- 能写一个简单 FastAPI 接口

---

## 三、阶段 2：Linux + Git

### 学习目标

能够在服务器上部署、运行和排查 AI 应用。

### 必学内容

- Linux 常用命令：`cd`、`ls`、`cat`、`tail`、`find`、`grep`、`ps`、`top`
- 远程操作：`ssh`、`scp`
- 进程和日志：`systemctl`、`journalctl`、`nohup`
- Git 基础：`clone`、`add`、`commit`、`pull`、`push`
- Git 协作：`branch`、`merge`、`rebase`、`stash`、`revert`

### 阶段成果

- 能把项目部署到服务器
- 能查看服务日志
- 能基于 Git 分支完成日常开发协作

---

## 四、阶段 3：FastAPI 后端开发

### 学习目标

能够开发 AI 应用的 HTTP API 服务。

### 必学内容

- 路由、请求参数、响应模型
- Pydantic 数据校验
- 依赖注入
- Middleware
- 异常处理
- 文件上传
- Streaming Response
- SSE
- WebSocket
- JWT 和基础鉴权

### 阶段成果

- 能写一个 Chat API
- 能返回流式响应
- 能接入前端页面
- 能设计基础接口文档

---

## 五、阶段 4：LLM 基础

### 学习目标

理解大模型的核心概念，能解释模型输出行为和常见参数。

### 必学内容

- Token
- Context Window
- Temperature
- Top-p
- System / User / Assistant Message
- Prompt
- Streaming
- Structured Output
- Function Calling
- 幻觉、上下文不足、指令冲突

### 阶段成果

- 能合理设置模型参数
- 能判断问题适合 Prompt、RAG 还是工具调用
- 能设计稳定的模型输入输出结构

---

## 六、阶段 5：Prompt Engineering

### 学习目标

能够为业务任务编写稳定、可复用、可评估的 Prompt。

### 必学内容

- 角色设定
- 任务描述
- 输入输出约束
- 示例驱动
- 分步骤推理
- JSON 输出
- 失败兜底
- Prompt 版本管理

### 阶段成果

- 能写信息抽取 Prompt
- 能写内容生成 Prompt
- 能写分类和路由 Prompt
- 能构建 Prompt 测试集

---

## 七、阶段 6：Embedding 与向量数据库

### 学习目标

理解语义检索原理，能够把文本转为向量并完成相似度搜索。

### 必学内容

- Embedding 概念
- 文本切分
- 向量相似度
- Top K
- Metadata
- Chroma、Milvus、Qdrant、pgvector
- 向量库增删改查

### 阶段成果

- 能构建本地知识库索引
- 能根据问题检索相关片段
- 能解释为什么检索结果不准确

---

## 八、阶段 7：RAG

### 学习目标

能够开发基于私有知识库的问答系统。

### 必学内容

- 文档加载
- 文本清洗
- Chunk 切分
- Embedding 入库
- Retriever
- Rerank
- Prompt 拼接
- 引用来源
- 召回率和准确率评估

### 阶段成果

- 能实现一个文档问答应用
- 能处理 PDF、Markdown、网页知识
- 能给出答案来源
- 能优化“答非所问”和“找不到资料”

---

## 九、阶段 8：Agent 与工具调用

### 学习目标

能够让模型根据任务选择工具、执行操作并整合结果。

### 必学内容

- Function Calling
- Tool Schema
- Planner / Executor
- ReAct
- Memory
- 多步任务拆解
- 工具调用失败处理
- 权限和安全边界

### 阶段成果

- 能实现天气、搜索、数据库查询工具
- 能让模型自动选择工具
- 能控制工具调用次数和风险

---

## 十、阶段 9：MCP

### 学习目标

理解 MCP 的角色和协议，能够开发一个可被 AI 客户端调用的工具服务。

### 必学内容

- MCP Server
- Tools
- Resources
- Prompts
- stdio / HTTP 传输
- JSON Schema
- 客户端配置
- 工具权限设计

### 阶段成果

- 能写一个文件查询 MCP
- 能写一个数据库查询 MCP
- 能在客户端中接入并调试 MCP 工具

---

## 十一、阶段 10：LangChain / LangGraph

### 学习目标

能够使用框架组织复杂 AI 应用流程。

### 必学内容

- Model、Prompt、Parser
- Retriever
- Chain
- Tool
- Agent
- StateGraph
- Node
- Edge
- Checkpoint

### 阶段成果

- 能用 LangChain 实现 RAG
- 能用 LangGraph 实现多节点 Agent
- 能处理流程中断、重试和状态保存

---

## 十二、阶段 11：Workflow 与部署

### 学习目标

能够用低代码工作流和工程化部署方式交付 AI 应用。

### 必学内容

- Dify
- n8n
- Coze
- Ollama
- vLLM
- Docker
- Docker Compose
- Nginx
- CI/CD
- 监控和日志

### 阶段成果

- 能用 Dify 搭建知识库应用
- 能用 n8n 编排自动化流程
- 能把 FastAPI + RAG 服务部署上线

---

## 十三、最终项目

建议至少完成 3 个项目：

1. AI Chat API：支持流式输出、历史记录和错误处理
2. 企业知识库问答：支持文档上传、检索、引用来源
3. Agent 工具助手：支持工具调用、多步任务和执行日志

最终能力标准：

- 能解释方案
- 能写出代码
- 能部署上线
- 能排查问题
- 能接受面试追问
