# BaronCyrus/dsh-packycode-api

⭐ 31 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/BaronCyrus/dsh-packycode-api) · 个人维护 · 中文 README

**DSH 插件：用 PackyCode API Key 实现模型路由、Key 轮换与余额显示**

面向 DeepSeek Harness（DSH）的插件，将 PackyCode（PackyAPI）的 API Key 接入 DSH：安装后模型选择器出现 PackyCode 分组，无需改 YAML 或另配 provider。核心机制包括多 Key 按顺序轮换（额度用尽或被拒绝时切换）、按分组匹配 Key 与模型、设置页展示各 Key 的余额与用量。Claude 的 cc 分组走本机官方 Claude Code CLI，其他分组走插件内 HTTP；支持网页搜索接管、图片生成、Codex/Antigravity CLI 集成。依赖已安装的 DSH 与 PackyCode API Key，凭据仅存本机。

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

- 自带 PackyCode 模型分组，无需配置 provider 或修改 YAML
- 多 Key 按顺序轮换，额度用尽或被拒时自动切换
- 按分组选 Key：当前 Key 分组不覆盖所选模型时自动改用合适的 Key
- 设置页展示每个 Key 的剩余、已用、额度与重置周期

## 适用场景

- 在 DSH 中使用 PackyCode 的多个 API Key 并自动轮换
- 按分组管理 Claude、GPT、DeepSeek 等模型的接入通道
- 查看各 Key 余额并控制聊天框余额显示

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: **用 PackyCode 的 API Key，在 DSH 里选模型、轮换 Key、看余额。**
> L23: |**自带模型路由**|安装后模型选择器出现 `PackyCode` 分组，不需要配置 provider，也不用改 `cordis.patch.yml`|
> L25: |**多 Key 按顺序使用**|额度用尽或 Key 被拒绝时自动切到下一个可用 Key；失败的那一步由重试接手|

## 星数曲线

```mermaid
xychart-beta
    title "BaronCyrus/dsh-packycode-api 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-10", "2026-12-18", "2026-12-19"]
    y-axis "stars" 24 --> 31
    line [25, 26, 27, 28, 29, 30, 30]
```

2026-11-20 25 → 2026-12-19 30（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `acdd26e1212f` · [字段定义](../../DATASET.md)*
