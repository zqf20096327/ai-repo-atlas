# harryopo/tdsf-terminal-agent

⭐ 86 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/harryopo/tdsf-terminal-agent) · [官网](https://harryopo.github.io/tdsf-terminal-agent/) · 个人维护 · 中文 README

**面向 Linux 运维与实训的 AI 终端工作台（Windows）**

Tauri 2 + React 19 桌面应用，将 Linux 终端、文件树、编辑器与运维 Agent 集成在同一工作区；SSH/SFTP 连接本地、WSL 或远程服务器。Agent 由 Strands Agents 驱动，注册 25 个工具，按观察/确认/自动/教学四档控制权限，写类命令走审批卡并核对真实回显。内置本地知识检索（SQLite FTS5 + sqlite-vec + RRF）与教学模式单步命令卡流程。上游为 Terax AI v0.8.6，采用 Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Strands Agents 驱动的单一 main Agent，25 个注册运维工具
- 四档交互：观察/确认/自动/教学，写类命令逐条审批并核对真实回显
- 本地知识检索：FTS5 关键词 + sqlite-vec 向量（BGE-small-zh）RRF 融合
- 教学模式一次一张命令卡，用户点击执行后依据真实输出继续

## 适用场景

- 让 AI 协助解释 Linux 报错并排查服务器问题
- 在生产环境以观察档做只读巡检，写操作走审批
- Linux 课堂或自学中逐条运行教学命令卡

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L32: TDSF 将 Linux 终端、文件树、编辑器和运维 Agent 放进同一个工作区。你可以让 Agent 解释报错、协助排查服务，也可以在教学模式中逐条运行命令，从实际输出理解下一步。
> L42: - 单一 `main` Agent，由 Strands Agents 驱动；**工具注册表是实现、Schema 与策略的唯一真源**，模型看到的参数与代码接收的参数由门禁钉住一致。
> L132: |Agent 运行时|Python sidecar + Strands Agents（DeepSeek / 智谱 / 通义 / Kimi / 豆包 / Ollama / 自定义 OpenAI 兼容端点）|

## 星数曲线

```mermaid
xychart-beta
    title "harryopo/tdsf-terminal-agent 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-27", "2026-12-16", "2026-12-17"]
    y-axis "stars" 85 --> 93
    line [91, 92, 91, 86, 86]
```

2026-11-18 91 → 2026-12-17 86（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `bff6de077d65` · [字段定义](../../DATASET.md)*
