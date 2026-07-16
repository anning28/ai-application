# AI 应用开发知识体系

AI 应用开发工程师需要同时具备“软件工程能力”和“模型应用能力”。下面按知识域拆分，方便查漏补缺。

---

## 一、编程基础

### Python

- 基础语法
- 函数和模块
- 面向对象
- 异常处理
- 文件读写
- JSON 处理
- 类型标注
- 虚拟环境
- 包管理
- 异步编程

### 工程习惯

- 目录结构清晰
- 配置和代码分离
- 日志可排查
- 错误可定位
- 接口有类型
- 依赖可复现

---

## 二、后端开发

### API 服务

- HTTP 基础
- REST API
- 请求参数
- 响应模型
- 状态码
- 异常处理
- 跨域
- 鉴权

### FastAPI

- 路由
- Pydantic
- Dependency Injection
- Middleware
- Background Tasks
- Streaming Response
- SSE
- WebSocket

### 数据存储

- SQLite / PostgreSQL
- Redis
- 对象存储
- 文件系统
- 向量数据库

---

## 三、LLM 基础

### 核心概念

- Token
- Context Window
- Prompt
- Message
- Temperature
- Top-p
- Streaming
- Structured Output
- Function Calling

### 常见问题

- 幻觉
- 上下文不足
- 过度服从错误指令
- JSON 格式不稳定
- 长文本截断
- 多轮对话污染
- 工具调用失败

---

## 四、Prompt Engineering

### Prompt 结构

- 角色
- 背景
- 任务
- 输入
- 输出格式
- 约束
- 示例
- 失败处理

### 典型任务

- 文本总结
- 信息抽取
- 分类判断
- 内容生成
- 代码生成
- 数据清洗
- 问答
- 路由分发

### 评估方法

- 固定测试集
- 人工评分
- 自动规则检查
- 多模型对比
- 回归测试

---

## 五、Embedding 与检索

### Embedding

- 文本向量化
- 语义相似度
- 向量维度
- 批量生成
- 模型选择

### 文档处理

- 文档加载
- 文本清洗
- Chunk 切分
- Overlap
- Metadata
- 去重

### 向量数据库

- Chroma
- Milvus
- Qdrant
- Weaviate
- pgvector

---

## 六、RAG

### 基础链路

```text
用户问题
  -> 问题改写
  -> 向量检索
  -> 关键词检索
  -> Rerank
  -> 拼接上下文
  -> LLM 生成答案
  -> 返回答案和引用
```

### 优化方向

- Chunk 策略
- 混合检索
- Rerank
- Query Rewrite
- Multi Query
- Context Compression
- 引用来源
- 答案置信度

### 评估指标

- 召回率
- 命中率
- 答案准确率
- 引用准确率
- 延迟
- 成本

---

## 七、Agent

### 核心组成

- 任务规划
- 工具选择
- 工具执行
- 观察结果
- 反思和重试
- 记忆
- 状态管理

### 工具类型

- 搜索工具
- 数据库工具
- 文件工具
- API 工具
- 浏览器工具
- 代码执行工具

### 工程风险

- 无限循环
- 工具误调用
- 权限过大
- 成本失控
- 输出不可控
- 状态污染

---

## 八、MCP

### 基础对象

- MCP Server
- MCP Client
- Tool
- Resource
- Prompt
- Transport

### 适合场景

- 把内部系统暴露给 AI 客户端
- 给模型提供可控工具
- 统一工具协议
- 复用企业已有 API 能力

### 开发重点

- JSON Schema 设计
- 参数校验
- 错误返回
- 权限控制
- 审计日志

---

## 九、AI 框架

### LangChain

- PromptTemplate
- ChatModel
- OutputParser
- Retriever
- Tool
- AgentExecutor

### LangGraph

- State
- Node
- Edge
- Conditional Edge
- Checkpoint
- Human-in-the-loop

### 使用原则

框架用于管理复杂流程，不用于掩盖基础能力。先理解原理，再使用框架。

---

## 十、部署与运维

### 模型部署

- Ollama
- vLLM
- llama.cpp
- GPU 显存
- 并发
- 量化

### 应用部署

- Docker
- Docker Compose
- Nginx
- HTTPS
- 环境变量
- CI/CD
- 日志
- 监控

### 生产关注点

- 超时
- 重试
- 限流
- 熔断
- 缓存
- 成本统计
- 数据安全

---

## 十一、项目能力

真正的能力体现在项目交付：

- 能把需求拆成模块
- 能选择合适技术方案
- 能写出可维护代码
- 能处理异常和边界
- 能给出部署方案
- 能评估效果和成本
- 能持续迭代
