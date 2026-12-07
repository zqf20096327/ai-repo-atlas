# daimonia-ai/STC-Simplified-Technical-Chinese

⭐ 133 · JavaScript · CC-BY-4.0 · 推送 2026-12-01 · [GitHub](https://github.com/daimonia-ai/STC-Simplified-Technical-Chinese) · [官网](https://daimonia.ai/open-source/stc/?utm_source=github&utm_medium=repository&utm_campaign=stc) · 组织维护 · 中文 README

**给 AI 用的中文写作规范与检查工具，让输出更简短一致**

STC 提供面向 AI 的中文写作规范，包含表达规则、推荐词表和检查工具三部分，规则按对话、文档、界面文案、指令编写四个场景组织，并定义了按'做完了／需要你／知会'三段组织的任务回执格式。接入方式有三种：通过 npm 安装 CLI 并以 `stc init` 装入项目、通过技能安装器装成 Agent skill（支持 claude-code/codex/hermes）、或在网页聊天中通过链接读取 WEB.md。`stc check` 可做机器检查并在发现问题时返回退出码 1，可接入 CI。规则与词表以 CC BY 4.0 发布，参考 ASD-STE100 的结构但独立编写。README 的评测部分声明受测配置中尚未证明稳定优于简短提示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供规则、词表与检查工具三部分，按四个场景组织规则
- CLI 的 stc check 返回退出码 1 可接入 CI
- 支持 CLI、独立 skill（claude-code/codex/hermes）与网页链接三种接入方式
- 规则与词表以 CC BY 4.0 发布，附评测报告与离线核对脚本

## 适用场景

- 让 AI 日常聊天和写文档时回复更简短、术语一致
- 开发 AI 产品或 agent 的团队规范系统提示词与输出
- 按机器可检查的中文写作标准审阅技术文档
- 规范按钮、提示、报错等界面文案的写法

## 场景标签

`提示工程` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L7: **STC 是给 AI 用的开源中文写作规范。** STC 提供表达规则、词表和检查工具，供 AI 生成、审阅和改写中文。可以通过命令行工具（CLI）、独立 skill（Agent 技能）或网页链接接入。
> L266: - 开发 AI 产品、编写 agent 的团队：系统提示词、规则文件、agent 的输出
> L326: 由 代梦智能（Daimonia） 发起并维护。STC 是开源项目，欢迎一起共建：提交词条、规则和 issue 都可以。

## 星数曲线

```mermaid
xychart-beta
    title "daimonia-ai/STC-Simplified-Technical-Chinese 星数(近 16 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 97 --> 138
    line [100, 122, 124, 125, 126, 127, 128, 127, 129, 130, 131, 133, 135, 134, 133, 133]
```

2026-11-07 100 → 2026-12-07 133（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f11cb2020660` · [字段定义](../../DATASET.md)*
