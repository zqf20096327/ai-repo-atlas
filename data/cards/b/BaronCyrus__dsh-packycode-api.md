# BaronCyrus/dsh-packycode-api

⭐ 31 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/BaronCyrus/dsh-packycode-api) · 个人维护 · 中文 README

**DSH 插件：用 PackyCode Key 选模型、轮换 Key、看余额**

面向 DeepSeek Harness（DSH）的插件，将 PackyCode（PackyAPI）的 API Key 接入 DSH：安装后模型选择器出现 PackyCode 分组，无需改 YAML 或另配 provider。核心机制包括多个 Key 按添加顺序轮换（额度用尽或被拒时切换）、按 Key 所属分组决定调用通道（cc 分组走本机官方 Claude Code CLI，其余走插件内 HTTP）、设置页展示每个 Key 的剩余/已用/额度/重置周期，以及可选将 DSH 的 web_search 改走 PackyCode。还支持 Codex CLI 与 Antigravity CLI 的安装检测与路径配置。凭据只存本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Key 按顺序轮换，额度用尽或被拒时自动切到下一个可用 Key
- 按 Key 分组自动选通道：cc 分组走官方 Claude Code CLI，其余走插件内 HTTP
- 设置页展示每个 Key 的余额、已用、额度、重置周期与用量条
- web_search 可接管为 PackyCode 搜索，后端在 DeepSeek 与 GPT 间切换

## 适用场景

- 在 DSH 中用 PackyCode 的多个 Key 管理模型调用额度
- 按分组自动选择 Claude/GPT 的调用通道
- 在对话中实时查看所选 Key 的剩余余额

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: **用 PackyCode 的 API Key，在 DSH 里选模型、轮换 Key、看余额。**
> L9: 安装后自带 `PackyCode` 模型分组，不用改 YAML，也不用另配 provider。
> L23: |**自带模型路由**|安装后模型选择器出现 `PackyCode` 分组，不需要配置 provider，也不用改 `cordis.patch.yml`|

## 星数曲线

```mermaid
xychart-beta
    title "BaronCyrus/dsh-packycode-api 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-03", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-26"]
    y-axis "stars" 25 --> 32
    line [26, 27, 28, 29, 30, 31, 31]
```

2026-11-27 26 → 2026-12-26 31（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7b2058ab8d17` · [字段定义](../../DATASET.md)*
