# ilang-ai/Mem-Forever

⭐ 38 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ilang-ai/Mem-Forever) · [官网](https://ilang-ai.github.io/Mem-Forever/) · 组织维护 · 中文 README

**给 AI agent 的 Git 原生持久记忆引擎，跨多个编码工具使用**

基于 iLang v5.0 协议的 Git 原生持久记忆引擎：一个私有 Git 仓库作为可移植的 agent 记忆库，通过 Kolmogorov 式生成推导（K→T→C）、里程碑交接（handoff/CURRENT.md）与确定性消除（::EXCLUDE）记录工作状态，启动时读取约 400 token 的 BRAIN.md，其余按需加载。凭证采用 plain/encoded/sealed 三态管理与仓库外机器授权（brain.py），恢复路径仅需 Python 3.10+ 标准库。支持无工具的网页聊天、有 shell 的各类编码 agent 及已打开仓库的 agent 三种使用方式。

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

- 以私有 Git 仓库存储记忆，启动上下文固定约 400 token 并按需懒加载
- 三态凭证管理（plain/encoded/sealed）与仓库外机器授权防止克隆携带权限
- 恢复路径仅依赖 Python 3.10+ 标准库，无第三方 CLI 依赖、零遥测
- 提供 brain.py 工具（init/check/handoff review/ledger/paste 等）与 5 份镜像指令文件

## 适用场景

- 在 Claude Code/Codex/Cursor 等工具间切换时让新 agent 接续上一步工作
- 把 README 粘贴进无工具的网页聊天以传递记忆
- 让 agent 安全地访问服务器凭证而不暴露或外泄密钥

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L49: > **Mem-Forever (v3.3)** is a Git-native persistent memory engine built on the iLang v5.0 protocol. One private Git
> L120: Both blocks end in the same place: a private brain on your disk, checked, on branch `main`, ready to push to an em

## 星数曲线

```mermaid
xychart-beta
    title "ilang-ai/Mem-Forever 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-30", "2027-01-01"]
    y-axis "stars" 27 --> 39
    line [28, 34, 36, 37, 38, 37, 38, 38]
```

2026-12-03 28 → 2027-01-01 38（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6c7db726b1f6` · [字段定义](../../DATASET.md)*
