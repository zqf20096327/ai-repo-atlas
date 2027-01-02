# Fei2411/TokenView

⭐ 30 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/Fei2411/TokenView) · 个人维护 · 中文 README

**为编码 Agent 读取本地日志的令牌用量与缓存效率仪表盘**

零依赖的本地仪表盘，读取 23 种编码 Agent 的本地会话日志（jsonl/sqlite 等），统计令牌用量、prompt 缓存效率、解码速度（tok/s、TTFT）并识别后端模型变体。纯 Python 标准库实现，只读本地数据并绑定 127.0.0.1，缓存到本地 SQLite WAL，支持中英双语界面与 macOS/Linux/Windows。面向使用编码 Agent 的开发者做本地用量与成本分析，不调用任何模型 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动发现并解析 23 种编码 Agent 的本地日志路径
- 拆分未缓存输入、5m/1h 缓存写入、缓存读取与输出令牌，支持本地价格覆盖
- 跟踪解码 tok/s 与 TTFT，标记后端模型变体/canary
- 零依赖：纯 Python 标准库 + 原生 ES Modules，无构建步骤

## 适用场景

- 查看各编码 Agent 的令牌用量与本地成本
- 分析 prompt 缓存命中率以优化调用方式
- 对比不同 Agent 会话的速度与模型指纹

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: Local, zero-dependency token usage, cache efficiency, and speed dashboard for coding agents.
> L30: - **CLI & Desktop**: Claude Code, Codex, Antigravity, Gemini CLI, Qwen Code, Kimi Code, Devin, DS Bot, Pi, OMP, Amp
> L60: - **Zero dependencies** — Pure Python stdlib + vanilla ES Modules, no build step or external CDNs.

## 星数曲线

```mermaid
xychart-beta
    title "Fei2411/TokenView 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 13 --> 31
    line [14, 29, 30, 30]
```

2026-12-28 14 → 2027-01-02 30（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1f6d327a7cef` · [字段定义](../../DATASET.md)*
