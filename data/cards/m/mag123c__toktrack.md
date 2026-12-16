# mag123c/toktrack

⭐ 196 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/mag123c/toktrack) · [官网](https://www.npmjs.com/package/toktrack) · 个人维护

**为使用 AI 编码 CLI 的开发者统一追踪 token 用量与成本**

用 Rust 编写的 CLI/TUI 工具，聚合 Claude Code、Copilot CLI、Codex CLI、Gemini CLI、Qwen Code 等多个 AI 编码 CLI 的会话日志，读取本地 JSONL/db 文件后计算 token 与费用，提供五标签 TUI 面板、daily/weekly/monthly/stats 命令、JSON 输出、SVG 用量报告与 shell prompt 集成。核心机制是持久化缓存：每日汇总写入 ~/.toktrack 且不可变，故在源 CLI（如 Claude Code 默认 30 天清理）删除原始会话文件后历史仍可查；成本对无自带价格的来源按 LiteLLM 牌价估算并以 ~ 标记，支持定价自定义与远程 Codex 日志的 ssh/rsync 同步。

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

- 持久化缓存使成本历史在 CLI 删除会话文件后仍保留，audit 命令可逐日核对数据状态
- 一个面板聚合 10 种 AI 编码 CLI 的 token 与费用数据
- simd-json + rayon 并行解析，冷启动约 1 秒、缓存查询约 0.04 秒
- 支持远程 Codex 日志经 ssh/rsync 同步与自定义定价文件

## 适用场景

- 查证几个月前在 Claude Code 上的总花费（原始日志已被清理）
- 把多个 AI 编码 CLI 的支出汇总到一个仪表盘按项目查看
- 在 shell 提示符里实时显示当日 AI 花费

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L13: Track usage across **all your AI coding CLIs** — Claude Code, GitHub Copilot CLI, Codex CLI, Gemini CLI, Qwen Code,
> L171: |CLI|Status|Data Location|

## 星数曲线

```mermaid
xychart-beta
    title "mag123c/toktrack 星数(近 4 点)"
    x-axis ["2026-11-17", "2026-11-30", "2026-12-14", "2026-12-16"]
    y-axis "stars" 194 --> 197
    line [196, 195, 196, 196]
```

2026-11-17 196 → 2026-12-16 196（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `5288730e6d21` · [字段定义](../../DATASET.md)*
