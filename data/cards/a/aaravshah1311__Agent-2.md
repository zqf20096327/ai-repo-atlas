# aaravshah1311/Agent-2

⭐ 217 · Python · GPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/aaravshah1311/Agent-2) · 个人维护

**本地运行的自主 AI agent 工具：写代码、跑终端、做安全任务**

在用户机器上运行的自主 agent harness，通过自备的 Gemini API key 调用模型，把提示转化为自主执行：写与调试代码、执行终端命令、管理文件、编排工具与多步工作流（DAG/Workflow/UltraCode 循环），并面向安全研究集成 Burp Suite 与 OWASP ZAP 的 MCP 桥接。提供 CLI、Web UI、Dual 三种入口，共享同一套工具分发器、记忆/规则表、diff 引擎与 SQLite 状态库（agent2.db），无账号、无遥测、无构建步骤。需 Python 3.9+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI/Web/Dual 三种入口共享同一工具分发器、记忆与 SQLite 状态
- 18 个 agent 工具，含命令执行、文件操作、web 搜索与文件格式转换
- 多步工作流以 DAG 任务图组织，含检查点恢复与五档验证判定
- MCP 桥接 Burp Suite 与 OWASP ZAP，支持 OpenAI/Anthropic 兼容自定义端点

## 适用场景

- 用自然语言驱动 agent 写代码、改代码并查看 diff
- 在终端里自动化执行命令与文件管理
- 安全研究中让 agent 配合 Burp/ZAP 执行任务
- 把目标句子转成多步工作流图并自动执行

## 场景标签

`编码 Agent` `AI 助手` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L3:  An autonomous AI agentic harness built to code anything, automate terminals, perform cybersecurity tasks, and execu
> L36: Agent-2 runs on your machine, talks to Google Gemini with your own API keys, and keeps
> L48: |🌐 **Web UI**|`agent2web.py`|Flask + Socket.IO at `http://localhost:1311` — streaming tool calls, multi-tab termina

## 星数曲线

```mermaid
xychart-beta
    title "aaravshah1311/Agent-2 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-24"]
    y-axis "stars" 169 --> 221
    line [173, 179, 182, 183, 193, 204, 205, 206, 212, 213, 214, 216, 217, 217]
```

2026-11-25 173 → 2026-12-24 217（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `66ec1abcbdda` · [字段定义](../../DATASET.md)*
