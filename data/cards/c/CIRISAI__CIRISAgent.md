# CIRISAI/CIRISAgent

⭐ 59 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/CIRISAI/CIRISAgent) · [官网](https://ciris.ai) · 个人维护

**给普通用户可核查推理过程的 AI 聊天助手**

开源 AI 聊天助手，提供常规对话之外加入问责机制：每条回答经伦理、常识、领域与推理脆弱性多道评估，决策附签名并写入哈希链审计日志，不确定时升级给指定人工。支持移动端（App Store/Google Play）、桌面与自托管（pip/pipx 安装，含本地 API 服务器与 Discord bot 适配器），托管版可登录 Google 免费使用或自带 API key。AGPL-3.0 许可，版本 2.x，处于活跃开发中，已在 Discord 社区审核场景运行。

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

- 每次决策带加密签名与哈希链审计日志
- 不确定决策升级给指定人工（Wise Authority）
- 伦理推理系统支持 29 种语言
- 可作 Discord bot 运行，提供 200+ API 端点

## 适用场景

- 在手机上使用可查看推理依据的聊天助手
- 自托管私有对话服务，数据不被记录
- 为 Discord 社区提供带审计的审核机器人

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L16: CIRIS replaces apps like ChatGPT and Grok everywhere you need AI. It's the
> L45: CIRIS wraps every AI response in a reasoning pipeline: multiple evaluation
> L87: Under the consumer app, CIRIS is a type-safe, auditable AI agent framework —

## 星数曲线

```mermaid
xychart-beta
    title "CIRISAI/CIRISAgent 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-21", "2026-12-24"]
    y-axis "stars" 57 --> 60
    line [58, 59, 59]
```

2026-11-25 58 → 2026-12-24 59（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `624165f81b1f` · [字段定义](../../DATASET.md)*
