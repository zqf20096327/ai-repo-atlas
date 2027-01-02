# sai-foundation/s-code

⭐ 11 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/sai-foundation/s-code) · [官网](https://code.sai.foundation) · 组织维护

**面向开发者的安全、快速、可自进化的编码 agent**

以 Rust 编写的命令行编码 agent，提供 Terminal 与 Web 两种界面，另有原生 Mac 桌面应用构建选项。强调三方面：安全（文件私密、命令沙箱、本地历史加密、共享可见可控）、速度（与基准 agent 的历史中位数对比：报告 token 减少 34.7%、耗时减少 6.6%）、自进化。当前为 Source-only Developer Preview（v0.1.0-preview.1），仅支持 macOS/Linux，需从源码安装，通过 setup 向导连接模型提供商并填入 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 文件私密、命令沙箱、本地历史加密的隐私控制机制
- Terminal 与 Web 共享本地会话
- 支持多提供商接入（SAI/OpenAI/Claude/Gemini/DeepSeek/OpenRouter/本地/自定义）
- ./s-code doctor 自检配置，源码脚本更新

## 适用场景

- 在终端中运行编码 agent 完成代码任务
- 需要本地历史加密与命令沙箱的隐私场景
- 接入自己的模型提供商与 API key 做开发

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: # S-Code: **safe, speedy, and self-evolving coding agent**
> L53: Choose your provider, enter your API key and pick a model.
> L66: **SAI · OpenAI · Claude · Gemini · DeepSeek · OpenRouter · Local · Custom**

## 星数曲线

```mermaid
xychart-beta
    title "sai-foundation/s-code 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-23 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `3bc28954d96a` · [字段定义](../../DATASET.md)*
