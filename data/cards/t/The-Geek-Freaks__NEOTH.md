# The-Geek-Freaks/NEOTH

⭐ 10 · Rust · Apache-2.0 · 推送 2026-11-11 · [GitHub](https://github.com/The-Geek-Freaks/NEOTH) · [官网](https://deepwiki.com/The-Geek-Freaks/NEOTH) · 组织维护

**本地优先的个人 AI 助手 daemon：记忆、审计与工具执行**

Rust 实现的本地优先个人 AI 系统：五层持久记忆（episode/profile/ground truth/consolidated/long-term）加 Obsidian/Paperless 外部知识库摄取，敏感操作经同意门控并留下带签名的 WAL 审计日志；插件运行在 WASM 沙箱，LLM 调用走多提供方路由。提供 GUI 与 CLI 双界面、四档自治级别、Kanban 式编码协作、自我诊断（Babel-Index 崩溃预测）与夜间自我改进流程。当前仅源码安装可用，crates.io 与签名发布版尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 五层记忆体系 + 外部 vault（Obsidian/Paperless）摄取
- 同意门控的敏感路径与 WAL 审计日志
- WASM 插件沙箱与多提供方 LLM 路由
- Babel-Index 对自身运行时的崩溃风险预测

## 适用场景

- 在一台机器上运行记住我批准内容的私人助手
- 让助手管理日常文档、日历与消息渠道
- 用本地模型零云调用地处理编码任务

## 场景标签

`AI 助手` `Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9:  NEOTH is the personal AI system for people who want a real assistant, not a
> L198: |**Memory**|Uses five durable memory tiers — episode, profile, ground truth, consolidated, long-term — plus your e
> L197: |**Brain**|Routes work through role-bound brain paths for fast answers, deeper reasoning, and verification.|

## 星数曲线

```mermaid
xychart-beta
    title "The-Geek-Freaks/NEOTH 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-31"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-26 10 → 2026-12-31 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `df19c902772a` · [字段定义](../../DATASET.md)*
