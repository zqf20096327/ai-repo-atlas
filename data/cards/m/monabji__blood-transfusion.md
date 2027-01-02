# monabji/blood-transfusion

⭐ 25 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/monabji/blood-transfusion) · [官网](https://monabji.github.io/blood-transfusion/) · 个人维护

**本地代理：为编码 agent 裁剪冗余上下文以降低 token 开销**

运行在本地 127.0.0.1:7777 的代理程序，位于编码 agent 与 AI 提供方之间：裁剪重复的测试日志、lockfile、重复文件读取等冗余内容，同时保持工具输出一致性以维持 prompt cache 折扣；出错时回传原始消息。提供终端界面可连接 agent、开关过滤、查看请求与节省金额，支持 audit 离线检查历史用量。11 MB 原生程序，Apache 2.0 许可；底层 Blood 语言为 pre-alpha，TLS 无独立安全审计，超过 250 KiB 的请求 p95 处理时间超过 1 ms。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地代理裁剪上下文并保持 prompt cache 命中
- 工具输出清理一次后按原文重发，避免静默缓存失效
- 提供 audit/run 等命令与终端界面查看请求与节省金额
- benchmark 表列出多模型的成本前后对比与解决率

## 适用场景

- 降低 Claude Code/Codex/OpenCode 会话的 API 费用
- 排查 prompt cache 被打断导致重复计费的问题
- 离线审计过往 agent 会话的 token 用量

## 场景标签

`编码 Agent` `LLM 可观测性` · 领域:编码与开发

## 证据(README 行号)

> L12: Every time you message a coding agent, it resends the whole conversation to the AI. That includes old test logs, re
> L14: Blood Transfusion runs on your computer and strips that clutter before the message leaves. It keeps your prompt cac
> L16: It is a free, 11 MB native program written in Blood. It works with Claude Code, Codex, OpenCode, and Gemini.

## 星数曲线

```mermaid
xychart-beta
    title "monabji/blood-transfusion 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 27
    line [5, 25, 25]
```

2026-12-31 5 → 2027-01-02 25（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0084ffd86730` · [字段定义](../../DATASET.md)*
