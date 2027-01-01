# xuhuawork/hermes-composer-predictions

⭐ 12 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/xuhuawork/hermes-composer-predictions) · [官网](https://hermes-agent.nousresearch.com/marketplace/composer-predictions) · 个人维护 · 中文 README

**为 Hermes Desktop 生成下一步提示词建议的插件**

面向 Hermes Desktop 输入框的插件：在助手回复完成后，通过宿主网关发起一次 llm.oneshot 调用，基于最近 6 条可见消息生成至多 4 张完整提示词卡片；点击卡片仅填充可编辑草稿、绝不自动发送，并带 5 秒两次点击防覆盖保护。提供 2D 键盘导航、内嵌设置弹窗、FLIP 布局动画与草稿缓存复用。通过 Hermes 官方插件目录安装，亦支持从 GitHub Releases ZIP 手动安装。仅适配 Hermes Desktop，不含后端工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 回复后生成至多 4 张上下文相关的完整提示词卡片（ask/refine/action/verify）
- 点击仅填充可编辑草稿，绝不自动发送，带 5 秒防覆盖保护
- 零外部 npm 依赖、零第三方端点与遥测，通过官方安全扫描
- 2D 方向键卡片导航与内嵌设置（数量/布局/语言/触发等）

## 适用场景

- Vibe Coding 多轮会话中快速衔接下一轮提示词
- 代码评审与迭代设计时获取具体的后续追问建议
- 保持逐会话提示缓存的同时减少手写提示词的开销

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L4: **为 Hermes Desktop 打造：判断更快、提示更准、让 Vibe Coding 心流不断档的下一步建议插件。**
> L14: hermes plugins install composer-predictions
> L93: |**Data & network boundary**|Reads at most the **latest 6 nonempty visible `user`/`assistant` messages** (`12,000`-

## 星数曲线

```mermaid
xychart-beta
    title "xuhuawork/hermes-composer-predictions 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-24", "2027-01-01"]
    y-axis "stars" 6 --> 14
    line [7, 8, 10, 12, 13, 12, 12]
```

2026-12-04 7 → 2027-01-01 12（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c39f495adc69` · [字段定义](../../DATASET.md)*
