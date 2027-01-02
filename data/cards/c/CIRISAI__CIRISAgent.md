# CIRISAI/CIRISAgent

⭐ 59 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/CIRISAI/CIRISAgent) · [官网](https://ciris.ai) · 组织维护

**可审计推理的开源 AI 助手，支持人工暂停与29种语言**

面向终端用户的对话式 AI 助手：每个回答经过伦理、常识、领域与推理脆弱性多轮检查，决策写入哈希链审计日志并带密码学签名，不确定时升级给指定人工（Wise Authority）。桌面与自托管通过 pip/pipx 安装，也可作为 Discord bot 运行；可接入托管模型或自带 API key。底层为类型安全的 agent 框架（22 个核心服务、6 总线架构、200+ API 端点），AGPL-3.0 许可，Windows 安装包有代码签名。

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

- 多轮评估管道：伦理/常识/领域/推理脆弱性检查，决策可查看理由
- 哈希链审计日志与密码学签名的可验证决策
- 不确定决策升级给指定人工而非猜测
- 整个伦理推理系统支持 29 种语言

## 适用场景

- 在设备本地运行注重隐私的对话助手
- 以 Discord bot 形式做社区内容审核
- 为教育与医疗等场景部署可审计的 AI 代理
- 作为开发者框架扩展适配器或嵌入应用

## 场景标签

`Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L45: CIRIS wraps every AI response in a reasoning pipeline: multiple evaluation
> L87: Under the consumer app, CIRIS is a type-safe, auditable AI agent framework —
> L16: CIRIS replaces apps like ChatGPT and Grok everywhere you need AI. It's the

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `72ab95476854` · [字段定义](../../DATASET.md)*
