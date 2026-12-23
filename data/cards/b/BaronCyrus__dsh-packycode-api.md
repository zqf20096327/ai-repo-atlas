# BaronCyrus/dsh-packycode-api

⭐ 31 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/BaronCyrus/dsh-packycode-api) · 个人维护 · 中文 README

**DSH 插件：用 PackyCode Key 做模型路由、多 Key 轮换与余额显示**

面向 DeepSeek Harness（DSH）的第三方插件：安装后在模型选择器中生成 PackyCode 分组，无需手写 provider 配置。核心机制包括按添加顺序的多 API Key 轮换（额度用尽或 401 时切换）、按网关分组匹配 Key 与模型的通道路由、设置页逐 Key 展示剩余/已用/额度/重置周期。Claude 的 cc 分组走本机官方 Claude Code CLI，GPT 的 codex 分组启动官方 Codex app-server，其余走插件内 HTTP。Key 仅存于本机凭据文件。安装需通过 DSH 插件页填带版本号的 npm 包名。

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

- 安装后自带 PackyCode 模型分组，无需改 YAML 或配置 provider
- 多 Key 按顺序轮换：额度用尽或 Key 被拒时自动切到下一个可用 Key
- 设置页显示每个 Key 的剩余、已用、额度、重置周期与用量条
- cc 分组的 Claude 由本机官方 Claude Code CLI 执行，插件内 HTTP 通道支持其他分组

## 适用场景

- 在 DSH 中用 PackyCode 的多个 API Key 管理模型接入与轮换
- 按 Key 所在分组自动匹配可用的 Claude/GPT/DeepSeek 通道
- 在对话界面直接查看各 Key 余额与用量

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: **用 PackyCode 的 API Key，在 DSH 里选模型、轮换 Key、看余额。**
> L23: |**自带模型路由**|安装后模型选择器出现 `PackyCode` 分组，不需要配置 provider，也不用改 `cordis.patch.yml`|
> L28: |**Claude 按分组选通道**|`cc` 分组只接受官方客户端，这些 Key 的 Claude 会话由本机 Claude Code 自己完成：它用自己的系统提示词和工具做事，DSH 显示每次工具调用，并负责授权、计划审阅和提

## 星数曲线

```mermaid
xychart-beta
    title "BaronCyrus/dsh-packycode-api 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-23"]
    y-axis "stars" 24 --> 32
    line [25, 26, 27, 28, 29, 30, 31, 31]
```

2026-11-24 25 → 2026-12-23 31（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `4b6cb334b1f6` · [字段定义](../../DATASET.md)*
