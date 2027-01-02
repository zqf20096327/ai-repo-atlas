# mufeedvh/code2prompt

⭐ 7,805 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/mufeedvh/code2prompt) · [官网](https://code2prompt.dev) · 个人维护

**把代码库转换为单个 LLM 提示词的 CLI 工具**

读取代码库并生成结构化提示词：按 glob 与 .gitignore 过滤文件、用 Handlebars 模板定制输出、统计 token 数并输出到剪贴板或文件；Git 集成可将 diff、日志与分支对比纳入提示词。以 Rust 核心 + CLI/TUI、Python SDK（PyPI）、MCP 本地服务四部分提供，附 Agent Skill 安装器。源码构建需 Git、Rust 与 Cargo，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TUI 交互式选择文件、组合模板并生成提示词
- 调用/导入图探索（entity-map 构建特性）
- Python SDK 绑定与 MCP 本地服务两种程序化接入方式
- token 估算、Git diff/日志/分支对比纳入提示词

## 适用场景

- 为 ChatGPT 等会话手动准备代码库上下文
- 通过 MCP 让 agent 应用读取本地代码库
- Python 脚本或 RAG 流水线中集成上下文生成
- 为编码 agent 安装技能以减少探索往返

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L24: **Code2Prompt** is a powerful context engineering tool designed to ingest codebases and format them for Large Langu
> L147: |🧱 Core Library Rust Core Badge|💻 CLI Tool CLI Badge|🐍 Python SDK Python SDK Badge|🤖 MCP Server MCP Server Badge|
> L149: |The internal, high-speed library responsible for secure file traversal, respecting `.gitignore` rules, and struct

## 星数曲线

```mermaid
xychart-beta
    title "mufeedvh/code2prompt 星数(近 21 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 7774 --> 7807
    line [7777, 7776, 7777, 7779, 7782, 7784, 7785, 7787, 7788, 7791, 7793, 7795, 7800, 7799, 7801, 7802, 7801, 7805, 7803, 7804, 7804]
```

2026-12-04 7,777 → 2027-01-02 7,804（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `53d52a48b69b` · [字段定义](../../DATASET.md)*
