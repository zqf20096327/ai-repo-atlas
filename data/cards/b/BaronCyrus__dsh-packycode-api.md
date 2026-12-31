# BaronCyrus/dsh-packycode-api

⭐ 32 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/BaronCyrus/dsh-packycode-api) · 个人维护 · 中文 README

**DSH 插件：用 PackyCode API Key 做模型路由与 Key 轮换**

面向 DeepSeek Harness（DSH）的插件，安装后自带 `PackyCode` 模型分组，无需手工配置 provider 或修改 YAML。功能包括：多 Key 按顺序轮换（额度用尽或被拒时自动切换）、按分组选择通道（cc 分组走本机 Claude Code CLI，其他分组走插件内 HTTP）、设置页显示每个 Key 的余额与用量、可选将 web_search 改走 PackyCode、独立图片 Key 支持生图与编辑。Key 仅存于本机凭据文件，通过桌面插件页安装，要求带精确版本号以避开 pnpm 的 24 小时延迟机制。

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

- 多 Key 按添加顺序轮换，额度用尽或 401 时自动切换并停用
- 按 Key 分组自动选择通道：cc 走官方 Claude Code CLI，其余走插件内 HTTP
- 设置页展示各 Key 剩余/已用额度、重置周期与用量条
- 可选将 DSH 的 web_search 后端改接 PackyCode（DeepSeek/GPT 两种协议）

## 适用场景

- 在 DSH 中集中管理多个 PackyCode Key 并自动轮换
- 按分组为 Claude/GPT/DeepSeek 模型选择不同计费通道
- 在聊天界面直接查看所选模型将消耗的 Key 余额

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
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-30", "2026-12-31"]
    y-axis "stars" 26 --> 33
    line [27, 28, 29, 30, 31, 32, 32]
```

2026-12-02 27 → 2026-12-31 32（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `d548f5f40f63` · [字段定义](../../DATASET.md)*
