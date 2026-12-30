# harryopo/tdsf-terminal-agent

⭐ 77 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/harryopo/tdsf-terminal-agent) · [官网](https://harryopo.github.io/tdsf-terminal-agent/) · 个人维护 · 中文 README

**面向 Linux 运维学习者的终端 AI 工作台，逐步教学执行**

基于 Tauri 2 + Rust 的桌面应用，将 SSH/SFTP 终端、文件树、编辑器与运维 Agent 放在同一工作区。Agent 由 Strands Agents 驱动，注册 25 个工具，执行走观察/确认/自动/教学四档权限：写操作逐条审批卡确认，命令与真实回显可见，哈希链审计与熔断限制单轮调用。教学模式一次出一张命令卡，由学习者本人执行后基于真实输出讲解。知识检索（SQLite FTS5 + sqlite-vec）在本机完成，推理由用户自行配置的模型服务完成。来自深圳信息职业技术大学 Linux 运维课程实训需求。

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

- 25 个注册工具，观察档在 Schema 层移除写类工具
- 教学模式一次一张命令卡，真实回显返回后继续讲解
- 纯 Rust SSH/SFTP，支持 TOFU 主机校验与三类端口转发
- 本地双路检索（FTS5 + sqlite-vec）RRF 融合，检索不外发

## 适用场景

- 课堂上带学生逐步执行 Linux 运维命令并理解输出
- 连接 SSH 服务器排查服务与日志问题
- 在审批卡控制下让 Agent 执行服务器管理操作

## 场景标签

`RAG` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L63: TDSF 将 Linux 终端、文件树、编辑器和运维 Agent 放进同一个工作区。你可以让 Agent 解释报错、协助排查服务，也可以在教学模式中逐条运行命令，从实际输出理解下一步。
> L74: |**教学实训**|教学档一次只给一张命令卡，由学习者本人执行，真实输出返回后再进入下一步；讲解覆盖原理、路径、设计、示例、易错点与练习，Agent 不代替学生跑完。|
> L92: - 单一 `main` Agent，由 Strands Agents 驱动；**工具注册表是实现、Schema 与策略的唯一真源**，模型看到的参数与代码接收的参数由门禁钉住一致。

## 星数曲线

```mermaid
xychart-beta
    title "harryopo/tdsf-terminal-agent 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-16", "2026-12-20", "2026-12-25", "2026-12-30"]
    y-axis "stars" 76 --> 92
    line [91, 86, 78, 77, 77]
```

2026-12-01 91 → 2026-12-30 77（-14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 low · 依据 README sha `de70106a0833` · [字段定义](../../DATASET.md)*
