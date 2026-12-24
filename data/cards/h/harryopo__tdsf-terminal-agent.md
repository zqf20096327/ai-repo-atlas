# harryopo/tdsf-terminal-agent

⭐ 77 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/harryopo/tdsf-terminal-agent) · [官网](https://harryopo.github.io/tdsf-terminal-agent/) · 组织维护 · 中文 README

**面向 Linux 运维实训的终端 AI 工作台，含教学模式**

基于 Tauri 的桌面应用，将 Linux 终端、文件树、编辑器与运维 Agent 集成在同一工作区，支持本地/WSL/SSH 连接。Agent 由 Python sidecar + Strands Agents 驱动，25 个注册工具覆盖命令执行、日志分析、防火墙与服务管理等，执行前按观察/确认/自动/教学四档权限审批，带风险分级、熔断与哈希链审计。教学模式一次只出一张命令卡，由学习者本人执行后基于真实回显继续讲解。知识检索用 SQLite FTS5 + sqlite-vec 在本地完成。Windows x64 提供安装包，源码运行需 Node/Rust/Python 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四档权限执行：观察档在 Schema 层移除写类工具，未知命令逐条审批
- 教学模式一次一张命令卡，由学习者执行后结合真实回显讲解
- 25 个注册工具覆盖运维动作、取证复盘与知识技能调用
- 本地双路检索（FTS5 + sqlite-vec，RRF 融合），检索不外发

## 适用场景

- 教学机房或自学中逐步练习 Linux 运维命令
- 通过 SSH 管理多台服务器并让 Agent 协助排查服务问题
- 让 Agent 结合本地知识库梳理日志、检查磁盘与 inode

## 场景标签

`RAG` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L60: TDSF 将 Linux 终端、文件树、编辑器和运维 Agent 放进同一个工作区。你可以让 Agent 解释报错、协助排查服务，也可以在教学模式中逐条运行命令，从实际输出理解下一步。
> L71: |**教学实训**|教学档一次只给一张命令卡，由学习者本人执行，真实输出返回后再进入下一步；讲解覆盖原理、路径、设计、示例、易错点与练习，Agent 不代替学生跑完。|
> L89: - 单一 `main` Agent，由 Strands Agents 驱动；**工具注册表是实现、Schema 与策略的唯一真源**，模型看到的参数与代码接收的参数由门禁钉住一致。

## 星数曲线

```mermaid
xychart-beta
    title "harryopo/tdsf-terminal-agent 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-16", "2026-12-20", "2026-12-24"]
    y-axis "stars" 77 --> 93
    line [92, 91, 86, 78, 78]
```

2026-11-25 92 → 2026-12-24 78（-14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `08cf14d3eda0` · [字段定义](../../DATASET.md)*
