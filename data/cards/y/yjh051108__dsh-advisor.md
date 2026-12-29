# yjh051108/dsh-advisor

⭐ 13 · JavaScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/yjh051108/dsh-advisor) · [官网](https://github.com/yjh051108/dsh-advisor#readme) · 个人维护 · 中文 README

**给 DeepSeek Harness 加第二模型审阅的顾问插件**

为 DeepSeek Harness（DSH）编写的开源插件：在主工作模型之外引入第二个模型，以相同上下文审阅主模型的产出，并回传改进建议；advisor 本身不编辑文件。支持按需调用（advisor 工具）、每 N 步周期性审阅与交付前审阅三种触发方式；可指定固定顾问模型或跟随主模型，支持推理力度选择、视觉模型图像输入、提示词预设编辑与 DSH Timeline 快照。失败时回退主模型。预编译 lib/ 随仓库分发，npm 注册表发布尚待完成，目前提供源码安装脚本。工作流设计借鉴 MiniMax Code 的 Expert Mode，声明与 MiniMax/DeepSeek 无隶属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种审阅时机：按需 advisor 工具、每 N 步周期审阅、交付前审阅
- 顾问模型可选固定默认或跟随主模型，含推理力度与逐会话覆盖
- 视觉感知：图像输入模型接收原生图像块，纯文本模型获得省略说明
- 可编辑提示词预设与 Timeline 只读快照集成，失败回退主模型

## 适用场景

- 在 DSH 编码会话中让第二个模型复核主模型的改动方向
- 设置周期性审阅以发现被主模型忽略的日志证据
- 交付前让视觉顾问模型检查界面成品的细节问题

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: An independent, open-source advisor plugin for DeepSeek Harness (DSH): a second model watches the working agent, cat
> L65: **Requirements:** DeepSeek Harness `0.3.0-rc.2` (other versions unverified), Node.js ≥ 22.12 for the local installe
> L106: When Advisor runs, the current session transcript — system prompt, messages, tool calls/results, and kept images f

## 星数曲线

```mermaid
xychart-beta
    title "yjh051108/dsh-advisor 星数(近 5 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-29"]
    y-axis "stars" 2 --> 14
    line [3, 8, 12, 13, 13]
```

2026-12-17 3 → 2026-12-29 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9daf6c73c4a3` · [字段定义](../../DATASET.md)*
