# ilang-ai/Mem-Forever

⭐ 37 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ilang-ai/Mem-Forever) · [官网](https://ilang-ai.github.io/Mem-Forever/) · 组织维护 · 中文 README

**给 AI agent 的 Git 原生持久记忆引擎**

基于 iLang v5.0 协议的 Git 原生持久记忆引擎：一个私有 Git 仓库作为可携带的 agent 大脑，通过 Kolmogorov 式生成推导、里程碑交接文件与三态密钥账本（plain/encoded/sealed）维护跨会话状态，启动时仅加载约 400 token 的 BRAIN.md 索引并按需读取主题文件。密钥授权存放在仓库外的机器 .git/config 中，恢复路径仅需 Python 3.10+ 标准库。支持无工具的网页聊天（粘贴消息）与带 shell 的 agent 两种接入方式，无外部 Python 依赖、无遥测。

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

- K→T→C 生成推导记忆，启动固定约 400 token，主题文件按需懒加载
- 三态密钥账本 + 仓库外机器授权（brain.grant），敏感门（root/payment/dns/registrar）需人工 OTP
- 恢复路径零口令、零 LLM 参与：python tools/brain.py ledger decode 仅需仓库与标准库
- 八种指令文件镜像（CLAUDE.md/AGENTS.md/GEMINI.md/.cursorrules 等）逐字节对齐 SKILL.md

## 适用场景

- 让 Claude Code/Codex 等编码 agent 在会话关闭后接续此前的工作状态
- 在 agent 工作流中安全管理服务器与 API 凭据并控制其访问范围
- 在无工具的网页聊天中通过粘贴消息携带记忆上下文

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L48: > **Mem-Forever (v3.3)** is a Git-native persistent memory engine built on the iLang v5.0 protocol. One private Git
> L119: Both blocks end in the same place: a private brain on your disk, checked, on branch `main`, ready to push to an em

## 星数曲线

```mermaid
xychart-beta
    title "ilang-ai/Mem-Forever 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 27 --> 39
    line [28, 34, 36, 37, 38, 37, 37]
```

2026-11-20 28 → 2026-12-19 37（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `bedb7b355de3` · [字段定义](../../DATASET.md)*
