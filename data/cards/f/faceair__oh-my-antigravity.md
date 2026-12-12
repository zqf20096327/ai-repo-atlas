# faceair/oh-my-antigravity

⭐ 3 · Rust · MIT · 推送 2026-12-12 · [GitHub](https://github.com/faceair/oh-my-antigravity) · 个人维护 · 中文 README

**给 Antigravity 编码 agent 加持久记忆、运行时与跨模型审查的扩展套件**

面向 Antigravity 编码 agent 的增强套件，解决四点：跨会话持久记忆（夜间任务将 session 日志浓缩为项目摘要、按仓库保存技能）、统一 Bun JS 运行时 agy-eval（池化 LSP、hashline 批量读写、rg/sh/ssh/fetchPage、操控真实登录 Chrome 与后台桌面应用）、并行 flash 子代理工作流、以及 OpenAI Codex 跨模型异步代码审查与停止时目标审计。以 git clone 源码安装，需 Python 3.9+ 与 Bun，支持 macOS/Linux/Windows。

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

- 跨会话自进化记忆：自动提炼经验并按仓库保存技能，夜间后台任务浓缩日志
- agy-eval 统一 Bun 运行时：池化 LSP、hashline 批量编辑、SSH/Chrome/桌面控制
- flash 并行子代理 + 自省审查 + OpenAI Codex 跨模型异步审查门
- 仅 1 个 MCP 服务器，daemon 按需启动并在闲置 30 分钟后自关

## 适用场景

- 让 Antigravity 跨会话记住项目架构与个人偏好
- 减少多文件重构时的 token 消耗与轮次
- 用另一个模型家族（Codex）审查主 agent 的代码改动
- 在后台操控真实登录的 Chrome 完成需要 SSO 的页面操作

## 场景标签

`Agent 记忆` `浏览器自动化` `代码审查` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: *Give Antigravity persistent memory, a unified Bun JS + LSP + Hashline runtime that cuts token burn in half, real lo
> L15: **`oh-my-antigravity`** fixes all four in one install—with **zero extra MCP bloat** and **full macOS, Linux, and Wi

## 星数曲线

```mermaid
xychart-beta
    title "faceair/oh-my-antigravity 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `41bff3747530` · [字段定义](../../DATASET.md)*
