# daimonia-ai/STC-Simplified-Technical-Chinese

⭐ 135 · JavaScript · CC-BY-4.0 · 推送 2026-12-15 · [GitHub](https://github.com/daimonia-ai/STC-Simplified-Technical-Chinese) · [官网](https://daimonia.ai/open-source/stc/?utm_source=github&utm_medium=repository&utm_campaign=stc) · 组织维护 · 中文 README

**给 AI 用的中文写作规范：规则、词表与检查工具**

STC 提供供 AI 生成、审阅和改写中文使用的表达规则、词表与检查工具，包含通用规则和对话、文档、界面文案、指令写作四个场景，并以“做完了/需要你/知会”三段式任务回执组织输出。接入方式有三种：npm 安装的 CLI（stc init/check/update，check 可接入 CI）、可装入 Claude Code/Codex/Hermes 等 Agent 的 skill，以及网页聊天读取外链。规则与词表按 CC BY 4.0 发布；README 的评测报告注明在受测配置中尚未证明稳定优于简短提示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 规则+词表+CLI 检查工具的组合，stc check 返回退出码可接入 CI
- 支持 CLI、独立 skill（Claude Code/Codex/Hermes）与网页链接三种接入方式
- 四个场景规则（对话/文档/界面/指令写作）与任务回执三段结构
- 结构参考 ASD-STE100，规则与词条独立编写

## 适用场景

- 让聊天 AI 的中文回复更简短、术语更一致
- 为 agent 系统提示词和规则文件制定中文写作标准
- 团队用机器检查技术文档的用词与表述
- 改写界面文案、报错提示等对客文字

## 场景标签

`AI 写作` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: **STC 是给 AI 用的开源中文写作规范。** STC 提供表达规则、词表和检查工具，供 AI 生成、审阅和改写中文。可以通过命令行工具（CLI）、独立 skill（Agent 技能）或网页链接接入。
> L279: |命令行工具|`stc init` 把 STC 装进项目，`stc check` 找出机器能判断的问题，`stc update` 更新到最新版本|`tools/`|

## 星数曲线

```mermaid
xychart-beta
    title "daimonia-ai/STC-Simplified-Technical-Chinese 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-14", "2026-12-17", "2026-12-18"]
    y-axis "stars" 126 --> 136
    line [127, 129, 130, 131, 133, 135, 134, 133, 134, 135, 135]
```

2026-11-19 127 → 2026-12-18 135（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4ec4fbcb2e69` · [字段定义](../../DATASET.md)*
