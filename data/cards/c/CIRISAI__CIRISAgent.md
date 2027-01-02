# CIRISAI/CIRISAgent

⭐ 59 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/CIRISAI/CIRISAgent) · [官网](https://ciris.ai) · 组织维护

**带可审计伦理推理与人工接管机制的 AI 助手**

面向终端用户的 AI 聊天助手，在每次回答外包裹多重评估管线：伦理、常识、领域知识与推理脆弱性检查，决策写入哈希链审计 trail，不确定时升级给指定人工（Wise Authority）。支持 29 种语言，可本地运行，提供托管代理与自带 key 两种模型接入方式；桌面端有 App Store/Google Play/Windows 安装包，也可 pipx/pip 安装或作为 Discord bot 运行。开发层面定位为带 22 个核心服务、200+ API 端点的 agent 框架。AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每次决策带签名与哈希链审计 trail，可公开核查
- 不确定决策升级给指定人工而非自行猜测
- 29 种语言的完整伦理推理系统
- 托管代理不记录提示词、不用于训练

## 适用场景

- 替代闭源聊天应用并保留可审查的推理过程
- 运行自己的 Discord 社区审核机器人
- 在本地设备自托管以保持对话数据私密

## 场景标签

`AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L16: CIRIS replaces apps like ChatGPT and Grok everywhere you need AI. It's the
> L45: CIRIS wraps every AI response in a reasoning pipeline: multiple evaluation
> L87: Under the consumer app, CIRIS is a type-safe, auditable AI agent framework —

## 星数曲线

```mermaid
xychart-beta
    title "CIRISAI/CIRISAgent 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-21", "2027-01-02"]
    y-axis "stars" 57 --> 60
    line [58, 59, 59]
```

2026-12-03 58 → 2027-01-02 59（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `1a885099cd48` · [字段定义](../../DATASET.md)*
