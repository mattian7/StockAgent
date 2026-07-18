# StockAnalysisAgent — 智能股票分析助手

## 📝 项目简介

实现一个可以基于实时行情数据、历史 K 线、技术指标、财务报表和新闻舆情，结合大语言模型进行多维度股票分析的智能助手。

## ✨ 核心功能

工具类：
- **实时行情** — 股价、涨跌幅、成交量、市盈率
- **历史 K 线** — 日线/周线数据，前复权
- **技术指标** — MA5/10/20/60、MACD(金叉死叉)、RSI(14)、布林带、支撑压力位
- **财务报表** — 营收、净利润、ROE、毛利率、资产负债率、每股收益
- **新闻舆情** — 近期公司及行业新闻

记忆类：
- **关注列表** — 持久化关注股票，自动个性化分析
- **分析历史** — 记录每次分析结论，支持跨会话回溯

RAG类：
- **投资知识库** — 内置 PE/PB/PEG 估值体系、技术指标解读、仓位管理、止损原则、A 股规则

上下文管理类：
- **对话上下文管理** — 对超长对话进行压缩，保持多轮分析连贯


## 🚀 快速开始

### 环境要求

- Python 3.10+
- 兼容 OpenAI 接口的 LLM API (DeepSeek / OpenAI / 其他)

### 安装

```bash
pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
```

### 配置

编辑 `.env`，填入你的 API：

```env
LLM_MODEL_ID="deepseek-v4-flash"
LLM_API_KEY="sk-xxxxxxxx"
LLM_BASE_URL="https://api.deepseek.com/v1"
```

### 运行

```bash
python app.py                # Web 前端 → http://127.0.0.1:7861
```


## 📁 项目结构

```
├── main.py               # CLI 菜单入口 (6 种运行模式)
├── app.py                # Gradio Web 前端 (流式输出)
├── framework_agent.py    # 框架版 Agent (15 个工具, 3 种范式)
├── tools.py              # akshare 数据工具 (行情/K线/财务/指标/新闻)
├── memory.py             # 记忆系统 (关注列表/分析历史/用户偏好)
├── rag.py                # 投资知识库 (估值/风控/A股规则, TF-IDF 检索)
├── context_manager.py    # 对话上下文管理 (自动压缩/Token 控制)
├── agent.py              # 手写 ReAct 解析+循环
├── plan_agent.py         # 手写 Planner + Executor
├── reflection_agent.py   # 手写 Memory + Reflection 循环
├── llm_client.py         # OpenAI 兼容 LLM 客户端
└── .env.example          # API 配置模板
```

