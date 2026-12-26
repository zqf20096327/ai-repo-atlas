# Piraz96/promptgear

⭐ 4 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Piraz96/promptgear) · [官网](https://andreapirazzini.it) · 个人维护

**Claude 桌面应用插件：按每条消息自动选择模型与档位以省费用**

以 Claude Code 插件形式安装到 Claude 桌面应用：在每条消息发出前判断任务类型（视频、网页、表格、文档、幻灯片、研究等 17 类），据此在 Haiku/Sonnet/Opus/Fable 间选模型并独立设定 effort 档位；任务足够大时开启 UltraCode 多 agent 拆分，长对话超过约 15 万 token 时自动调用 /compact 生成接续摘要以降低重复读取成本。支持命令开关各功能；UltraCode 真实菜单按压仅 macOS 可选且需辅助功能权限。面向使用 Claude 桌面应用的个人用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按消息级别自动选择模型（Haiku/Sonnet/Opus/Fable）与 effort 档位
- 结合最近三条消息与上一回答结尾理解语境（如 'Try again' 提升档位）
- UltraCode 按任务是否可拆为约十个以上独立子任务自动开关
- 超过 150,000 token 的对话自动生成接续式摘要压缩

## 适用场景

- 减少 Claude 订阅额度或 API 费用消耗
- 长对话中自动压缩历史以控制重复读取成本
- 大型批量任务自动决定是否启用多 agent 拆分

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: **Save tokens without thinking about it.** Promptgear is an automatic gearbox for Claude. You write. It reads the re
> L36: Open a new chat in the **Code** tab of the Claude desktop app. That's it.

## 星数曲线

```mermaid
xychart-beta
    title "Piraz96/promptgear 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f34462cf6ee0` · [字段定义](../../DATASET.md)*
