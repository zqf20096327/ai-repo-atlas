# JSONbored/loopover

⭐ 23 · TypeScript · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/JSONbored/loopover) · [官网](https://loopover.ai) · 个人维护

**自主 AI 代码审查 Agent：自动审查并合并 GitHub PR**

面向 GitHub 仓库维护者与贡献者的自动化开发工具：审查 Agent 基于 CI 状态、变更后完整文件内容与代码库 RAG 对 PR 进行评分与门控，可自主 approve、request changes、merge 或 close，并通过 dry-run/pause/freeze/kill-switch 控制开关。包含 @loopover/mcp（为 AI 客户端提供门控预测、分支预检等工具）、@loopover/miner（无人值守多仓库运行时）与 Bittensor SN74 挖矿支持。仅支持自托管；托管 API 已于 2026-11-30 停用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自主审查 Agent：基于 CI 状态、完整文件内容与代码库 RAG 生成审查并执行 merge/close 门控
- 隐私边界声明：遥测仅含四个匿名字段，公共评论不含钱包/hotkey/信任分
- MCP 包支持 codex/claude/cursor 客户端一键配置
- 安全扫描：PR 输入的提示注入中和与泄露密钥检测

## 适用场景

- 为开源仓库自动处理 PR 审查与合并队列
- 在个人 AI 客户端中接入门控预测与重复 PR 检测工具
- 作为 Bittensor SN74 挖矿者的自主运行时参与挖矿

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: - **For maintainers (self-hosted):** an autonomous review agent works the PR queue end-to-end — AI review grounded 
> L94: |MCP package|@loopover/mcp|
> L103: npm install -g @loopover/mcp@latest

## 星数曲线

```mermaid
xychart-beta
    title "JSONbored/loopover 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-26"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-27 22 → 2026-12-26 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `63387075b2f9` · [字段定义](../../DATASET.md)*
