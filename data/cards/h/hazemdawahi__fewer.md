# hazemdawahi/fewer

⭐ 76 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/hazemdawahi/fewer) · 个人维护

**降低 Claude Code 长输出 token 消耗的本地 CLI 工具**

面向 Claude Code 用户的本地 CLI 工具：长输出（测试日志、文件、网页）以短版本进入聊天，全文保留在本机，Claude 需要时按需取回。机制包括短版本替换、预读消息中提到的文件、聊天重读达 80K token 后自动开启新会话、长运行助手交接给新助手以丢弃历史。自测基准在 GitHub 的 Linux/Windows 机器上跑 9 项任务，共 216 次运行并自动核对答案。提供 fewer tokens/analyze/memory 等命令及 1.3 版的十余个配置开关；依赖本机已安装 Claude Code。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 长输出以短版本进入聊天，全文留在本机可按需取回
- 聊天重读 80K token 后自动转移到新会话接续上下文
- 提供 fewer tokens/analyze 等命令统计与定位 token 消耗
- 1.3 版提供十余个可选配置开关（remember/pick/safe_skills 等）

## 适用场景

- 在 Claude Code 长会话中减少重复读入日志和文件消耗的 token
- 统计并分析自己的 token 花在哪里
- 为 README 生成基于自己实测节省量的 badge

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5:  Claude reads the short version of long outputs. The full text stays on your computer for when it needs more.
> L78:  Without Fewer, a long output (a test run, a log, a file, a web page) goes into the chat in full, and Claude reads 
> L89: Nothing to do: use Claude Code as usual, in any project. It uses Fewer by itself. These are for you:

## 星数曲线

```mermaid
xychart-beta
    title "hazemdawahi/fewer 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17"]
    y-axis "stars" 4 --> 81
    line [10, 25, 33, 50, 55, 57, 62, 74, 75, 75]
```

2026-12-02 10 → 2026-12-17 75（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `cf99a8e3aad4` · [字段定义](../../DATASET.md)*
