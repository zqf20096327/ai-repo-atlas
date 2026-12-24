# BaronCyrus/dsh-packycode-api

⭐ 31 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/BaronCyrus/dsh-packycode-api) · 个人维护 · 中文 README

**让 PackyCode API Key 接入 DSH 的插件：选模型、轮换 Key、查余额**

DeepSeek Harness（DSH）的插件，安装后自带 PackyCode 模型分组，无需手写 provider 配置。核心机制：多 Key 按添加顺序轮换（额度用尽或 401 时停用并切换）、按分组匹配 Key 与模型通道、设置页展示每个 Key 的余额/额度/重置周期。Claude 的 cc 分组走本机 Claude Code CLI，其余分组与 GPT 部分分组走插件内 HTTP；可选接管 web_search、图片生成、Codex/Antigravity CLI 安装与更新。Key 仅存于本机凭据文件。依赖 DSH 宿主，不能独立运行。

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

- 多 Key 顺序轮换：额度用尽或被拒时自动切下一个 Key
- 按 Key 分组自动匹配可用模型的执行通道（CLI/HTTP）
- 设置页显示各 Key 余额、已用、额度与重置周期
- 可选接管 DSH 的 web_search 与图片生成通道

## 适用场景

- 在 DSH 中用 PackyCode 中转的 Claude/GPT/DeepSeek 模型对话
- 管理多个 API Key 的额度并在用尽时自动切换
- 查看每个 Key 的余额与用量，控制模型通道成本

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
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-24"]
    y-axis "stars" 24 --> 32
    line [25, 26, 27, 28, 29, 30, 31, 31]
```

2026-11-25 25 → 2026-12-24 31（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f9c877b71d06` · [字段定义](../../DATASET.md)*
