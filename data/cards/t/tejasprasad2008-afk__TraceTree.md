# tejasprasad2008-afk/TraceTree

⭐ 44 · Python · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/tejasprasad2008-afk/TraceTree) · [官网](https://tracetree-sigma.vercel.app/) · 个人维护

**可疑包运行时行为分析工具：沙箱执行并映射进程级联树检测供应链攻击**

TraceTree 在隔离的 Docker 沙箱（默认断网）中以 strace 追踪 PyPI/npm 包、DMG、EXE 的安装执行过程，解析系统调用后用 NetworkX 构建进程/文件/网络有向图，结合 8 条行为签名、5 种时序模式、YARA 签名与随机森林异常检测输出恶意判定，并提供 JSON/SARIF 行为回执供审查门禁使用。附带 macOS 隐私离线验证器（cascade-audit）与本地 Workbench 仪表盘。支持 OpenAI/Anthropic/OpenRouter/Ollama 作为 LLM 后端，未配置时可回退到启发式模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Docker 沙箱断网执行 + strace 全量系统调用追踪
- NetworkX 有向行为图 + 8 条行为签名与 5 种时序模式
- RandomForest/IsolationForest 异常检测与严重度加权评分
- 输出 JSON/SARIF 行为回执，MCP 服务器安全分析

## 适用场景

- 安装新 PyPI/npm 包前审查其运行时行为是否恶意
- 检测 typosquat、凭证窃取、反向 shell 等供应链攻击
- 审计桌面应用的零遥测与本地执行声明

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L28: 1. **Leg 1: Sandbox Isolation (The Trap)** — Executes targets in isolated Docker containers (or a high-performance 
> L164: On a fresh clone, TraceTree installs the frontend and orchestrator dependencies, then opens the local Workbench. T

## 星数曲线

```mermaid
xychart-beta
    title "tejasprasad2008-afk/TraceTree 星数(近 4 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-12-04", "2026-12-05"]
    y-axis "stars" 41 --> 45
    line [42, 43, 44, 44]
```

2026-11-02 42 → 2026-12-05 44（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 low · 依据 README sha `c6f8ade77c14` · [字段定义](../../DATASET.md)*
