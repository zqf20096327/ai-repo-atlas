# ilang-ai/Mem-Forever

⭐ 37 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ilang-ai/Mem-Forever) · [官网](https://ilang-ai.github.io/Mem-Forever/) · 组织维护

**为 AI 编码 Agent 提供跨工具持久记忆的 Git 原生引擎**

基于 iLang v5.0 协议的 Git 原生持久记忆引擎：用一个私有 Git 仓库承载 Agent 的记忆，包含里程碑交接（handoff/CURRENT.md）、凭证三态账本（plain/encoded/sealed）与仓库外的机器授权（brain.grant）。记忆不存代码状态，仅存推理线索；启动通过约 400 token 的 BRAIN.md 加按需加载。要求 git 与 Python 3.10+，零外部 Python 依赖，通过克隆模板仓库初始化。支持 Claude Code、Codex、Cursor、Gemini CLI 等工具，也支持纯粘贴对话场景。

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

- Kolmogorov 式生成推导记忆：BRAIN.md 启动约 400 token，主题文件按需加载
- 三态凭证账本（plain/encoded/sealed）+ 仓库外机器授权与 OTP 门控
- ::BOUNDARY 边界的来源（provenance）标注与写/读时审查
- 所有者零口令恢复路径（brain.py ledger decode，仅依赖 Python 标准库）

## 适用场景

- 在多个 AI 编码工具间迁移并延续同一份工作记忆
- 让 Agent 安全持有服务器/API 凭证且防止提示注入
- 终端崩溃或换机后由下一个 Agent 从精确步骤继续任务

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L48: > **Mem-Forever (v3.3)** is a Git-native persistent memory engine built on the iLang v5.0 protocol. One private Git
> L50: ## Why Mem-Forever? Four Algorithmic Breakthroughs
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `61ea81623192` · [字段定义](../../DATASET.md)*
