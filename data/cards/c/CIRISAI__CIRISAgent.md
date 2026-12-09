# CIRISAI/CIRISAgent

⭐ 58 · Python · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/CIRISAI/CIRISAgent) · [官网](https://ciris.ai) · 个人维护

**可审计的伦理 AI 助手，支持自托管与移动端**

CIRIS 是一个开源 AI 助手：在每次响应外包一层推理管线，依次执行伦理、常识、领域知识与推理脆弱性检查，决策写入哈希链审计日志并经密码学签名；不确定时升级给指定人工（Wise Authority）。支持 29 种语言，可本地运行或自托管，也可接入 Discord 作为社区审核机器人，已有生产部署。面向终端用户与开发者，提供 pip/pipx 安装、服务器安装脚本与 200+ API 端点的 agent 框架。限制：版本 2.x，仍在活跃开发中，不提供医疗建议。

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

- 每个决策经伦理/常识/领域/脆弱性四重检查并可查看理由
- 哈希链审计日志与密码学签名的可验证决策
- 不确定决策升级给指定人工，支持人类暂停机制
- 29 种语言的完整伦理推理系统

## 适用场景

- 替代闭源聊天应用获取可审计的 AI 对话
- 用 Discord 机器人做社区内容审核
- 在本地或自有服务器上自托管保证隐私
- 作为 agent 框架扩展适配器或嵌入式部署

## 场景标签

`Agent 框架` `AI 助手` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L16: CIRIS replaces apps like ChatGPT and Grok everywhere you need AI. It's the
> L45: CIRIS wraps every AI response in a reasoning pipeline: multiple evaluation
> L87: Under the consumer app, CIRIS is a type-safe, auditable AI agent framework —

## 星数曲线

```mermaid
xychart-beta
    title "CIRISAI/CIRISAgent 星数(近 4 点)"
    x-axis ["2026-11-10", "2026-11-13", "2026-11-20", "2026-12-09"]
    y-axis "stars" 57 --> 60
    line [58, 59, 58, 58]
```

2026-11-10 58 → 2026-12-09 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `80503e45fe46` · [字段定义](../../DATASET.md)*
