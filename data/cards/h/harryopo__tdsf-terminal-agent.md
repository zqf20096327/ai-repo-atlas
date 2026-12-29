# harryopo/tdsf-terminal-agent

⭐ 77 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/harryopo/tdsf-terminal-agent) · [官网](https://harryopo.github.io/tdsf-terminal-agent/) · 组织维护 · 中文 README

**给 Linux 运维学习者与教师提供带分级审批与教学模式的终端 AI 工作台**

基于 Tauri 2 的终端优先 Linux 运维工作台：将本地/WSL/SSH 终端、SFTP 文件树、编辑器与运维 Agent 集成于同一工作区。Agent 由 Strands Agents 驱动，提供 25 个注册工具，权限分观察/确认/自动/教学四档，未知命令与状态变更逐条审批，配风险分级、熔断与哈希链审计。教学档一次输出一张命令卡，由学习者本人执行并基于真实回显继续讲解。知识检索用 SQLite FTS5 与 sqlite-vec 在本地完成。Windows x64 提供安装包，源码运行需 Node.js、Rust、Python。源于深圳信息职业技术大学 Linux 运维课程实训需求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 观察/确认/自动/教学四档权限，写操作逐条审批并有熔断与硬底线黑名单
- 教学模式一次一张命令卡，由学习者执行后结合真实回显讲解
- 纯 Rust SSH/SFTP：多标签独立连接、TOFU 主机校验、三类端口转发
- 本地知识检索：SQLite FTS5 + sqlite-vec 双路召回，RRF 融合，检索不外发

## 适用场景

- 在教学机房上一堂逐步纠错的 Linux 实训课
- 自学 Linux 运维时让 Agent 逐条讲解命令与报错
- 通过 SSH 管理多台服务器并审批运维命令的执行
- 在本地导入文档为知识库辅助日志排查

## 场景标签

`RAG` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L60: TDSF 将 Linux 终端、文件树、编辑器和运维 Agent 放进同一个工作区。你可以让 Agent 解释报错、协助排查服务，也可以在教学模式中逐条运行命令，从实际输出理解下一步。
> L89: - 单一 `main` Agent，由 Strands Agents 驱动；**工具注册表是实现、Schema 与策略的唯一真源**，模型看到的参数与代码接收的参数由门禁钉住一致。
> L184: 发布形态是 **Windows x64 NSIS 安装包**（当前用户级安装，不需要管理员权限）。

## 星数曲线

```mermaid
xychart-beta
    title "harryopo/tdsf-terminal-agent 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-16", "2026-12-20", "2026-12-25", "2026-12-29"]
    y-axis "stars" 76 --> 92
    line [91, 86, 78, 77, 77]
```

2026-11-30 91 → 2026-12-29 77（-14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `75223ed870d0` · [字段定义](../../DATASET.md)*
