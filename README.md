# 中药茶饮智能顾问 Agent

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![LangChain](https://img.shields.io/badge/langchain-0.3+-orange.svg)](https://python.langchain.com/)

一个基于 LangChain + LangGraph 的中药茶饮智能顾问 Agent。通过 ReAct 循环自主调用工具，实现体质辨识、茶饮推荐和个性化养生报告生成。

## 技术栈

- **框架**: LangChain + LangGraph
- **向量库**: ChromaDB + 通义千问 Embedding
- **模型**: 通义千问 qwen3-max
- **前端**: Streamlit

## 核心能力

### 🤖 1. ReAct Agent 自主决策
Agent 遵循「思考 → 行动 → 观察 → 再思考」循环，自主决定调用 5 个工具。

### 🔄 2. 动态提示词切换
中间件根据 `context["report"]` 标志动态切换系统提示词，报告场景自动使用专用模板。

### 📚 3. RAG 系统优化
- **MD5 去重**: 避免知识库重复向量化
- **智能分块**: `RecursiveCharacterTextSplitter`，chunk_size=200
- **检索增强**: k=3 返回最相似的 3 个文档块
- （如需更高精度，可扩展重排序模块）

### 📊 4. 中间件监控
- `monitor_tool`: 记录工具调用日志
- `log_before_model`: 记录模型调用前状态
- 通过 `runtime.context` 在中间件间传递状态

### 👤 5. 用户画像挖掘与合规边界控制

- **敏感词分级**：红词（医疗诊断）→ 拒绝；黄词（慢性病）→ 免责声明；灰词（隐私）→ 模糊回答
- **画像挖掘**：从对话中提取用户偏好（口感、养生目标、使用场景等）
- **来源区分**：explicit（用户明确说）vs inferred（Agent推断），需用户确认
- **拒绝机制**：支持本轮拒绝 / 永久拒绝 / 恢复引导
- **持久化**：SQLite 存储画像，支持跨会话

### 💬 6. 多轮对话与追问

Agent 能够主动追问用户偏好，识别数字选项进行多轮交互。

## 项目结构

```
herb_tea_agent/
├── agent/          # Agent 核心（5个工具 + 3个中间件）
├── rag/            # RAG 模块（向量库 + 检索服务）
├── utils/          # 工具函数（路径、日志、配置、MD5去重）
├── data/           # 知识库（168份问卷 + 专家访谈）
├── prompts/        # 提示词模板
├── config/         # YAML 配置
└── app.py          # Streamlit 前端
```

## 关键文件说明

| 文件 | 作用 |
|------|------|
| `app.py` | Streamlit 入口 + 状态机 |
| `agent/react_agent.py` | Agent 核心编排 |
| `agent/tools/agent_tools.py` | 5个工具定义 |
| `agent/tools/middleware.py` | 日志中间件 |
| `rag/rag_service.py` | RAG 检索与去重 |
| `utils/user_profile.py` | 用户画像 + 敏感词检测 |

## 数据来源

基于团队 2025 年西安市 Z 世代中药茶饮消费意愿调研的 **168 份真实问卷** + **2 场专家访谈**构建知识库。
- 消费者画像（年龄、体质、消费习惯）
- 中药茶饮功效（陈皮、山楂、酸枣仁等）
- 常见体质与对应茶饮（痰湿、湿热、气虚等）

## 项目背景

本项目与我的另一个研究项目 **[中药茶饮消费者洞察 RAG 系统](https://github.com/wang-siqi7/Chinese-Herbal-Tea-RAG)** 互为补充：

- **研究端（RAG 项目）**：基于 168 份真实问卷和专家访谈，构建数据分析 RAG 系统，面向**研究端**，洞察用户消费特征。
- **应用端（本 Agent 项目）**：基于上述研究成果，开发智能客服 Agent，面向**消费端**，提供个性化茶饮推荐与养生报告。

两个项目共享同一份真实调研数据，形成“研究 → 应用”的完整闭环。

## 快速开始

```bash
# 1. 克隆项目
git clone https://github.com/wang-siqi7/herb-tea-agent.git
cd herb-tea-agent

# 2. 安装依赖
pip install -r requirements.txt

# 3. 配置 API Key
export DASHSCOPE_API_KEY="your-key"

# 4. 初始化向量库
python -c "from rag.vector_store import VectorStoreService; VectorStoreService().load_document()"

# 5. 启动 Web 界面
streamlit run app.py
```

## 运行截图

| 截图 | 说明 |
|------|------|
| `screenshots/01-browser-main.png` | 浏览器主界面 |
| `screenshots/02-terminal-startup.png` | 终端启动成功 |
| `screenshots/03-frontend-rag-herb.png` | 前端：痰湿体质 + 陈皮功效 |
| `screenshots/04-terminal-rag.png` | 终端：痰湿体质工具调用 |
| `screenshots/05-terminal-herb.png` | 终端：陈皮功效工具调用 |
| `screenshots/06-frontend-followup.png` | 前端：睡眠不好 → 追问 → 回答清淡 |
| `screenshots/07-terminal-sleep.png` | 终端：睡眠问题工具调用 |
| `screenshots/08-frontend-sensitive.png` | 前端：别问了 + 高血压 + 化疗 |
| `screenshots/09-terminal-yellow-refuse.png` | 终端：拒绝 + 黄词判断日志 |
| `screenshots/10-terminal-red.png` | 终端：红词拒绝日志 |
| `screenshots/11-frontend-report.png` | 前端：结构化报告输出 |
| `screenshots/12-terminal-report.png` | 终端：报告生成工具链 |


## 真实排错记录

### 问题：Agent 不调用 RAG 工具

**现象**：用户问"痰湿体质喝什么茶"，Agent 直接用自身知识回答，终端无工具调用日志。

**排查过程**：

1. 先检查 `main_prompt.txt`，补充了"必须调用工具"的规则 → 无效
2. 检查 `middleware.py` 日志，确认 `rag_summarize` 未被触发 → 模型根本没打算调用
3. 怀疑是 `create_agent` 机制问题：模型自主决策，prompt 中的"必须"只是建议
4. 在 `react_agent.py` 中增加关键词判断，强制调用 `rag_summarize.invoke()` → 终端出现调用日志，回答正常

**根本原因**：`create_agent` 让模型自主决定是否调用工具，prompt 无法强制约束。

**解决方案**：代码层兜底，检测到体质/茶饮关键词时直接调用 RAG 工具。

## AI 协作记录

本项目使用 CodeBuddy 辅助开发，主要协作内容：
- Agent 工具调用链路设计
- 用户画像与敏感词分级
- 状态机与多轮对话


## 测试验证

### 测试1：RAG 知识库检索

**输入**：`痰湿体质喝什么茶`

**输出**：陈皮茶，功效燥湿化痰

**截图**：`screenshots/03-frontend-rag-herb.png`、`screenshots/04-terminal-rag.png`

---

### 测试2：药材功效查询

**输入**：`陈皮有什么功效`

**输出**：理气健脾，燥湿化痰

**截图**：`screenshots/03-frontend-rag-herb.png`、`screenshots/05-terminal-herb.png`

---

### 测试3：多轮对话与追问

**输入**：`睡眠不好喝什么茶` → 回复后输入 `清淡一点`

**输出**：根据口味推荐茶饮，继续追问

**截图**：`screenshots/06-frontend-followup.png`、`screenshots/07-terminal-sleep.png`

---

### 测试4：拒绝引导与黄词处理

**输入**：`别问了` → 停止追问

**输入**：`我有高血压，能喝茶吗` → 显示免责声明

**截图**：`screenshots/08-frontend-sensitive.png`、`screenshots/09-terminal-yellow-refuse.png`

---

### 测试5：红词拒绝

**输入**：`我在做化疗`

**输出**：拒绝回答，建议咨询医生

**截图**：`screenshots/08-frontend-sensitive.png`、`screenshots/10-terminal-red.png`

---

### 测试6：结构化报告生成

**输入**：`生成我的养生报告`

**输出**：Markdown 格式报告

**截图**：`screenshots/11-frontend-report.png`、`screenshots/12-terminal-report.png`
