# incredible404-rgb/Colab-yoga

⭐ 45 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/incredible404-rgb/Colab-yoga) · 个人维护 · 中文 README

**托盘工具：管理 Colab 租用的 GPU 并提供本地模型端点**

常驻系统托盘的桌面工具，管理在 Google Colab 上租用的 GPU：唤醒机器、加载 Hugging Face 模型、显示余额与分状态花费记录、闲置 30 分钟自动释放、后台反复抢空闲机器（最长 6 小时）。模型加载后在 127.0.0.1:3427 提供 OpenAI/Anthropic 兼容端点，可填入 Claude Code、Codex、OpenCode 等 agent 使用，并通过 MCP 允许 agent 查余额、换模型。Windows 与 Apple 芯片 Mac 提供 Releases 压缩包，需付费 Colab 算力。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 系统托盘内完成租机、加载模型、看余额、释放的全流程
- 闲置 30 分钟自动释放与后台最长 6 小时反复抢机
- 127.0.0.1:3427 固定本地端点，提供 OpenAI 与 Anthropic 兼容接口
- MCP 接口允许 agent 查余额、换模型、改闲置时间

## 适用场景

- 在付费 Colab 上租 GPU 跑大模型并控制花费
- 把租到的模型接入 Claude Code 等 AI 编程工具
- G4 空闲少时后台持续抢机并在到手时通知

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: Colab-yoga 是一个个人做的小工具，用来管理在 Google Colab 上租的 GPU。它常驻系统托盘，租机器、加载大模型、看余额、用完释放，都在一个窗口里完成。支持 Windows 和 Apple 芯片的 Mac。
> L9: 模型跑起来以后，在这台电脑上始终用同一个地址访问：`http://127.0.0.1:3427`。用浏览器打开就能对话，也可以填进 Claude Code、Codex、OpenCode 这类 AI 编程工具（下文叫 agent），让
> L55: |OpenAI 兼容地址|`http://127.0.0.1:3427/v1`|

## 星数曲线

```mermaid
xychart-beta
    title "incredible404-rgb/Colab-yoga 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-12", "2026-12-30", "2027-01-02"]
    y-axis "stars" 40 --> 46
    line [41, 43, 42, 45, 45]
```

2026-12-04 41 → 2027-01-02 45（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b36388898054` · [字段定义](../../DATASET.md)*
