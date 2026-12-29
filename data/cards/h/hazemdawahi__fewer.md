# hazemdawahi/fewer

⭐ 77 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/hazemdawahi/fewer) · 个人维护

**Claude Code 的本地 token 节省工具：长输出只读摘要**

面向 Claude Code 用户的本地 CLI 工具：长输出（测试日志、文件、网页）以短版本进入对话，全文保留在本机，Claude 需要时可按段取回。通过短版本、预读文件、长对话自动换新会话、辅助代理移交历史四种机制降低每轮重复读取的 token。安装时展示全部改动并询问确认，提供 fewer tokens/analyze/off 等命令与 1.3 版多项配置开关，含 9 项日常任务的基准脚本可自行复现。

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

- 长输出短版本化，全文留在本机可按需取回
- 长对话重读超 80K token 时自动转新会话延续上下文
- 提供 fewer tokens --why、fewer analyze 等用量统计命令
- 基准脚本 python3 bench/bench.py 可自行复现结果

## 适用场景

- 长时间使用 Claude Code 做开发，降低会话 token 消耗
- 需要查看日志、读大文件、网页查询等日常编码任务
- 想统计并展示自己实际节省的 token 数

## 场景标签

 · 领域:开发者工具/LLM 用量管理

## 证据(README 行号)

> L5:  Claude reads the short version of long outputs. The full text stays on your computer for when it needs more.
> L78:  Without Fewer, a long output (a test run, a log, a file, a web page) goes into the chat in full, and Claude reads 
> L89: Nothing to do: use Claude Code as usual, in any project. It uses Fewer by itself. These are for you:

## 星数曲线

```mermaid
xychart-beta
    title "hazemdawahi/fewer 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-27", "2026-12-29"]
    y-axis "stars" 4 --> 83
    line [10, 25, 33, 50, 55, 57, 62, 74, 75, 76, 77, 77]
```

2026-12-02 10 → 2026-12-29 77（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `b7c81009c5bc` · [字段定义](../../DATASET.md)*
