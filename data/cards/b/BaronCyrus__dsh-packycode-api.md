# BaronCyrus/dsh-packycode-api

⭐ 31 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/BaronCyrus/dsh-packycode-api) · 个人维护 · 中文 README

**在 DSH 中使用 PackyCode API Key 的模型路由与 Key 轮换插件**

面向 DeepSeek Harness（DSH）用户的插件：安装后自动生成 PackyCode 模型分组，无需手写 provider 配置；支持多 Key 按顺序轮换、按分组匹配可用模型、余额与用量显示。Claude 的 cc 分组走本机官方 Claude Code CLI，其他分组与 GPT、DeepSeek 等走插件内 HTTP；另提供网页搜索路由、图片生成、Codex/Antigravity CLI 管理等能力。Key 仅存于本机 DSH 凭据文件。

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

- 安装后自带 PackyCode 模型分组，无需配置 provider 或修改 YAML
- 多 Key 按顺序轮换：额度用尽或被拒绝时自动切换，分组不匹配时按分组改用
- 设置页显示每个 Key 的剩余、已用、额度与重置周期
- 网页搜索可路由到 PackyCode，后端在 DeepSeek 与 GPT 间切换

## 适用场景

- 在 DSH 中集中管理多个 PackyCode Key 并自动轮换
- 查看每个 Key 的余额与用量再决定模型选择
- 让 Claude/GPT/DeepSeek 模型按分组自动匹配可用通道

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: **用 PackyCode 的 API Key，在 DSH 里选模型、轮换 Key、看余额。**
> L9: 安装后自带 `PackyCode` 模型分组，不用改 YAML，也不用另配 provider。
> L23: |**自带模型路由**|安装后模型选择器出现 `PackyCode` 分组，不需要配置 provider，也不用改 `cordis.patch.yml`|

## 星数曲线

```mermaid
xychart-beta
    title "BaronCyrus/dsh-packycode-api 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-22"]
    y-axis "stars" 24 --> 32
    line [25, 26, 27, 28, 29, 30, 31, 31]
```

2026-11-23 25 → 2026-12-22 31（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8525ae3b87d0` · [字段定义](../../DATASET.md)*
