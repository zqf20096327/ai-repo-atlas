# CIRISAI/CIRISAgent

⭐ 59 · Python · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/CIRISAI/CIRISAgent) · [官网](https://ciris.ai) · 组织维护

**可审计的伦理 AI 助手：签名决策与人工叫停**

开源 AI 助手，每个回答经过伦理、常识、领域知识、推理脆弱性多轮评估管道，决策写入哈希链审计 trail 并密码签名；不确定时升级给指定人工（Wise Authority），用户持有停止权限。支持 29 种语言，可本地运行或自托管。面向需要可核查 AI 交互的个人与组织，也可作为可审计 agent 框架供开发者扩展（22 个核心服务、6-bus 消息架构、200+ API 端点）。AGPL-3.0 许可，已在 Discord 社区审核中生产使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个决策带密码签名与哈希链审计 trail
- 不确定决策升级给指定人工（Wise Authority）
- 29 种语言的完整伦理推理系统
- 伦理框架（Constitution）公开可审阅

## 适用场景

- 在设备本地或自托管运行可核查的 AI 聊天助手
- 作为 Discord 社区审核机器人生产部署
- 基于其 agent 框架开发可审计的扩展应用
- 教育、医疗等场景需要决策可追溯的 AI 接入

## 场景标签

`AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: ### A safer, more ethical AI assistant — one you can actually check.
> L45: CIRIS wraps every AI response in a reasoning pipeline: multiple evaluation
> L87: Under the consumer app, CIRIS is a type-safe, auditable AI agent framework —

## 星数曲线

```mermaid
xychart-beta
    title "CIRISAI/CIRISAgent 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-21", "2026-12-22"]
    y-axis "stars" 57 --> 60
    line [58, 59, 59]
```

2026-11-23 58 → 2026-12-22 59（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `260b66c8b908` · [字段定义](../../DATASET.md)*
