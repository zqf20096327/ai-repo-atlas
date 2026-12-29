# 7df-lab/devo

⭐ 345 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/7df-lab/devo) · [官网](https://devo.7df.ai/) · 个人维护 · 中文 README

**单 Python Kernel 架构的开源 AI Agent，面向离线企业环境**

轻量级开源 AI Agent，以 Python 为唯一工具：每次工具调用等价于在 Jupyter Notebook 执行一个 Cell，多次调用共享同一 Kernel，上下文压缩不影响已读取的数据与变量。Agent 能力通过 list_agents、send_message 等原子 Python 函数开放给模型，可自行封装协作逻辑并配合长期记忆实现自我改进。支持 OpenAI/Anthropic/Google 等多种接口协议，可自定义上下文长度、输入模态等参数；提供在线脚本安装与面向断网环境的完整离线安装包及依赖预设集合。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Python Kernel 共享状态，上下文压缩后仍保留工作成果
- Harness 原子能力以 Python 函数开放，Agent 可编程扩展自身
- 支持 OpenAI Chat Completions / Responses / Anthropic Messages / Google Generative AI 四种接口
- 提供离线安装包与按场景的依赖预设（办公/数据分析/工程/安全等）

## 适用场景

- 在无法访问互联网、只能用私有化部署模型的企业环境中运行 Agent
- 对同一份 Excel 数据连续多轮提问，避免重复读取
- 让不同模型的多个 Agent 分工协作（如看图 + 写代码）
- 让 Agent 为无开放 API 的内部系统编写适配工具或做浏览器自动化

## 场景标签

`Agent 记忆` `浏览器自动化` `数据分析` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: # 1. devo — 开源的 AI Agent
> L11: devo 是一个轻量级、开源的 AI Agent，支持多种接口方式接入各种大语言模型。目前支持 `OpenAI Chat Completions` / `Responses` / `Anthropic Messages` / `G
> L91: 为此，devo 可以分析已有系统的前端（客户端）代码，识别可用的 API，并自行编写适配这些系统的工具。对于缺少合适 API 的系统，devo 还可以通过 Playwright 和 Chromium 实现浏览器自动化。

## 星数曲线

```mermaid
xychart-beta
    title "7df-lab/devo 星数(近 12 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 344 --> 351
    line [347, 348, 349, 350, 348, 349, 347, 348, 347, 346, 345, 345]
```

2026-11-30 347 → 2026-12-29 345（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `db5d8864ba66` · [字段定义](../../DATASET.md)*
