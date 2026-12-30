# ronitgupta138/BurnRate

⭐ 33 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ronitgupta138/BurnRate) · 个人维护

**AI 编码代理的成本守护代理：预算硬上限与缓存泄漏告警**

用 Rust 编写的零开销反向代理与终端 HUD，嵌入在 Claude Code、Cursor、Codex 等编码代理与模型 API 之间：监控会话花费、令牌消耗速率与提示缓存命中率，达到预算上限时终止失控循环，并在缓存被破坏时告警。安装通过 cargo，支持 wrap 单条代理命令（--max-spend）或独立代理守护进程模式，内置含 90% 缓存折扣的各家模型价格表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零开销反向代理 + 终端实时 HUD（花费/燃烧率/缓存健康）
- 硬预算上限（--max-spend）终止失控重试循环
- 提示缓存失效泄漏告警
- 内置 Claude/GPT-4o/DeepSeek 模型价格表含缓存读折扣

## 适用场景

- 给 Claude Code 等代理会话设置花费硬上限
- 排查提示缓存被时间戳等动态内容破坏导致的费用暴涨
- 在 tmux 中运行代理守护进程统一管理多个代理的 API 支出

## 场景标签

 · 领域:开发者工具/LLM 成本管理

## 证据(README 行号)

> L21: A lightweight, zero-overhead reverse proxy and CLI HUD that gives developers absolute cost control and prompt-cache
> L30: `burnrate` acts as an in-line cost shield: a zero-latency reverse proxy and terminal HUD that monitors session spen
> L66: # Wrap Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "ronitgupta138/BurnRate 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-23", "2026-12-30"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-12-01 32 → 2026-12-30 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `980aa449238a` · [字段定义](../../DATASET.md)*
