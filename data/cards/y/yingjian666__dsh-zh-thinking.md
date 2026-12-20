# yingjian666/dsh-zh-thinking

⭐ 27 · JavaScript · MIT · 推送 2026-11-18 · [GitHub](https://github.com/yingjian666/dsh-zh-thinking) · 个人维护 · 中文 README

**让 DeepSeek Harness Agent 思维链保持简体中文的插件**

DeepSeek Harness（DSH）的宿主插件：启动时调用 systemPrompt.section() 往系统提示词注册一段「用简体中文思考」的规则，约束思维链、规划、工具调用推理与自我审查使用中文，缓解工具返回英文内容导致的语言漂移。全文 73 行、零外部依赖，支持 DSH Desktop 图形安装、本地目录 link、.tgz 文件三种安装途径，并给出各内核版本的兼容性实测清单。作者声明为个人学习项目，不承诺持续维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 systemPrompt.section() 注入中文思考约束（order 20，persona 之后）
- 零依赖、单文件实现（lib/index.js 73 行），便于安装前审查
- 支持 GitHub / 本地目录 / .tgz 三种安装途径
- 记录各 DSH 内核版本（0.1.1 至 0.2.2-rc.x）的兼容状态

## 适用场景

- 长会话中防止 Agent 思维链漂移成英文
- 希望可读性：让模型思考过程以中文呈现
- 不想修改 AGENTS.md 而走 systemPrompt 独立注入通道

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L24: 让 DeepSeek Harness 里 Agent 的**内部思考过程**——思维链（chain-of-thought）、逐步规划、工具调用前后的推理、自我审查——始终使用**简体中文**的宿主插件（host plugin）。
> L42: ## 快速安装（DSH Desktop 4.1+）
> L91: - 生命周期自动回收：插件卸载 / 上下文停止时干净地移除注册的 section

## 星数曲线

```mermaid
xychart-beta
    title "yingjian666/dsh-zh-thinking 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-11-26", "2026-12-19", "2026-12-20"]
    y-axis "stars" 23 --> 28
    line [24, 25, 26, 27, 27]
```

2026-11-21 24 → 2026-12-20 27（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cccb8562f9da` · [字段定义](../../DATASET.md)*
