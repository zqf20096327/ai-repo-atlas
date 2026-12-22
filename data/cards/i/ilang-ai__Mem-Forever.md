# ilang-ai/Mem-Forever

⭐ 37 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ilang-ai/Mem-Forever) · [官网](https://ilang-ai.github.io/Mem-Forever/) · 个人维护

**给 AI agent 提供 Git 原生持久记忆与凭据管理的引擎**

基于 iLang v5.0 协议的 Git 原生持久记忆引擎（v3.3）：一个私有 Git 仓库作为跨工具的 agent 大脑，用 Kolmogorov 派生、里程碑交接与确定性消除替代对话堆积，声明启动上下文开销约 400 token 且不随历史增长；凭据采用 plain/encoded/sealed 三态与仓库外机器授权，恢复路径仅依赖 Git 仓库与 Python 3.10+ 标准库。支持无工具网页聊天（粘贴消息）与带 shell 的 agent 两种接入方式，仅要求 git 与 Python，无第三方依赖、无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- K→T→C 生成式派生记忆，声明启动上下文约 400 token 且不随会话数增长
- 三态凭据（plain/encoded/sealed）与仓库外 .git/config 机器授权机制
- ::BOUNDARY 来源溯源与写入/读取双重审查，agent 不可篡改边界
- 单命令零口令恢复（brain.py ledger decode），恢复路径零 LLM 参与

## 适用场景

- 让 Claude Code/Codex 等编程 agent 跨会话延续工作状态与决策记录
- 在多个 AI 编程工具间迁移而不丢失项目记忆与凭据访问权限
- 管理 agent 可访问的服务器、API 与密钥并防提示注入窃取授权
- 无工具的网页聊天中通过粘贴消息读取/写回记忆块

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L49: > **Mem-Forever (v3.3)** is a Git-native persistent memory engine built on the iLang v5.0 protocol. One private Git
> L64: - **O(1) Startup Tax + Lazy On-Demand Loading**: Every session boots through `BRAIN.md` (**measured at ~400 tokens*

## 星数曲线

```mermaid
xychart-beta
    title "ilang-ai/Mem-Forever 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-22"]
    y-axis "stars" 27 --> 39
    line [28, 34, 36, 37, 38, 37, 37]
```

2026-11-23 28 → 2026-12-22 37（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `61cb97300b9d` · [字段定义](../../DATASET.md)*
