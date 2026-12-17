# harryopo/tdsf-terminal-agent

⭐ 86 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/harryopo/tdsf-terminal-agent) · [官网](https://harryopo.github.io/tdsf-terminal-agent/) · 个人维护 · 中文 README

**面向 Linux 运维学习者的终端 AI 工作台**

基于 Tauri 2 的 Windows 桌面应用，将本地/WSL/SSH 终端、文件树、编辑器与运维 Agent 放入同一工作区。Agent 由 Strands Agents 驱动，提供 25 个注册工具（服务管理、日志分析、网络诊断等），执行前按观察/确认/自动/教学四档分级审批，含风险分级、凭据读取提审、熔断与哈希链审计。教学模式每次只出一张命令卡，由学习者本人执行并查看真实回显。本地知识检索用 SQLite FTS5 + sqlite-vec 双路召回。用户需自配模型服务 API Key。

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

- 四档交互：观察/确认/自动/教学，写类工具按风险分级审批
- 纯 Rust SSH/SFTP 客户端，支持密钥库、TOFU 主机校验与端口转发
- 本地知识检索：FTS5 关键词 + sqlite-vec 向量，RRF 融合，检索不外发
- 教学模式单张命令卡逐步执行，真实输出返回后进入下一步

## 适用场景

- 教学机房或自学时逐条执行 Linux 命令并理解输出
- 连接远程服务器排查服务问题并让 Agent 解释报错
- 在审批卡上逐条核对 Agent 送入终端的命令与回显
- 本地导入文档后在运维工作区内检索知识

## 场景标签

`RAG` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L36: TDSF 将 Linux 终端、文件树、编辑器和运维 Agent 放进同一个工作区。你可以让 Agent 解释报错、协助排查服务，也可以在教学模式中逐条运行命令，从实际输出理解下一步。
> L65: - 单一 `main` Agent，由 Strands Agents 驱动；**工具注册表是实现、Schema 与策略的唯一真源**，模型看到的参数与代码接收的参数由门禁钉住一致。
> L90: - 检索全程在本地完成：SQLite **FTS5** 关键词 + **sqlite-vec** 向量语义（fastembed / BGE-small-zh，512 维），两路结果用 RRF 融合。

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `2ca9a1ac8403` · [字段定义](../../DATASET.md)*
