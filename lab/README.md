# MiniHarness 实战项目

本目录包含《智能体 Harness 工程指南》全书配套的实战项目—— **MiniHarness**，一个最小但完整的 Agent Harness 系统。完整的架构说明、代码索引和使用教程见[附录 D](../appendix/miniharness_index.md)。

## 快速开始

项目使用 [uv](https://docs.astral.sh/uv/) 管理 Python 环境和依赖，精确解析结果记录在 `uv.lock` 中。

```bash
# 进入项目目录
cd lab

# 根据锁文件创建 .venv，并安装项目及 dev 依赖组
uv sync --locked

# 配置 LLM（复制并编辑 .env）
cp .env.example .env

# 运行示例智能体（默认只开放只读文件工具）
uv run python examples/simple_agent.py "读取 README.md 并总结项目"

# 运行全部测试
uv run pytest tests/ --cov=mini_harness --cov-fail-under=80

# 运行与 CI 相同的静态检查和发行包构建
uv run python -m mypy mini_harness
uv run python -m pylint mini_harness
uv run python -m build
```

`uv sync` 会根据 `pyproject.toml` 与 `uv.lock` 自动创建或更新 `.venv`，无需手动激活虚拟环境。修改依赖时使用 `uv add "包名==版本"`（开发依赖加 `--dev`）或 `uv remove "包名"`，随后一并提交 `pyproject.toml` 和 `uv.lock`；使用 `uv run <命令>` 即可在项目环境中执行。

MiniHarness 兼容所有 OpenAI API 格式的 LLM 服务（OpenAI、DeepSeek、通义千问、Ollama 等），详见 `.env.example`。

## 项目结构

```text
lab/
├── pyproject.toml       # 项目配置和依赖
├── uv.lock              # 跨平台依赖锁文件
├── .env.example         # 环境变量示例
├── README.md            # 本文件
├── mini_harness/        # 源代码包
│   ├── application.py   # 统一组合入口
│   ├── core/            # 核心接口定义，第 2 章
│   ├── runtime/         # 运行时引擎与检查点，第 4 章
│   ├── tools/           # 工具层，第 5 章
│   ├── memory/          # 记忆子系统，第 6 章
│   ├── models/          # 模型集成，第 7 章
│   ├── orchestration/   # 任务编排，第 8 章
│   ├── mcp/             # MCP 集成，第 9 章
│   ├── reliability/     # 可靠性与可观测性，第 11 章
│   ├── security/        # 安全防护，第 12 章
│   └── utils/           # 工具函数
├── tests/               # 测试套件
└── examples/            # 使用示例
```

## 章节对照

| 模块 | 对应章节 | 关键概念 |
|------|---------|---------|
| `core/` | 第 2 章：架构全景 | 消息系统、工具接口、事件定义 |
| `application.py` | 跨章节集成 | 上下文、安全执行、重试、事件追踪、检查点和工具路由 |
| `runtime/` | 第 4 章：运行时引擎 | 智能体循环、流式事件、状态管理、工具调用检查点 |
| `tools/` | 第 5 章：工具层设计 | 工具注册、执行流水线、内置工具 |
| `memory/` | 第 6 章：记忆子系统 | 多层记忆、上下文组装、自动整合 |
| `models/` | 第 7 章：模型集成 | 模型抽象、输出解析、质量门控、熔断器 |
| `orchestration/` | 第 8 章：任务编排 | 状态机、任务管理、子智能体、模型生成任务图（LLM 规划器） |
| `mcp/` | 第 9 章：MCP 集成 | 官方 SDK client、stdio/Streamable HTTP、认证、生命周期、动态发现与 Schema 缓存 |
| `reliability/` | 第 11 章：可靠性 | 日志、追踪、监控、容错机制 |
| `security/` | 第 12 章：安全体系 | 权限、路径校验、护栏、安全执行 |

## 许可证

与本书一致，采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 许可证。
