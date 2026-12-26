# maojueshi008-cyber/maojueshi-relationship-mcp

⭐ 16 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/maojueshi008-cyber/maojueshi-relationship-mcp) · [官网](https://fsdyj.cc/knowledge/theories) · 个人维护 · 中文 README

**给 AI 客户端用户接入猫爵士情感关系分析 MCP 的指南**

本仓库包含远程 MCP 服务的客户端接入文件：MCP 配置示例、Agent Skill 文件夹与一个仅依赖 Python 3 标准库的命令行客户端，可接入 Claude Code、Codex、OpenCode、WorkBuddy、Cursor 等支持远程 MCP 的客户端。分析引擎运行在 fsdyj.cc 服务端，源码不公开；仓库同时收录 7 条原创关系理论摘要与计费、边界声明文档。付费指令需在官网领取 API Key，免费指令有额度限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供远程 MCP 端点（Streamable HTTP）与多客户端 Skill 目录接入方式
- 9 个子指令覆盖关系诊断、定位、识人、策略与回话建议
- 命令行客户端仅需 Python 3 标准库即可调用
- 免费指令（诊断/说明）无 Key 可用，付费指令按积分计费

## 适用场景

- 在 Claude Code 中通过对话获得关系状态诊断与下一步沟通建议
- 把猫爵士技能包安装到多个 AI 客户端复用
- 用命令行脚本直接调用关系分析工具

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L1: # 猫爵士 · 情绪与关系分析 MCP（Maojueshi Relationship MCP）
> L18: > 本仓库只包含**客户端接入文件**（MCP 配置、Skill 说明、命令行客户端）。分析引擎运行在 fsdyj.cc 服务端，源码不公开。
> L26: |`/maojueshi:zhenduan`|多轮聊天，聊完给出关系诊断（红 / 黄 / 绿灯）。**建议先用这个**|免费（有额度）|

## 星数曲线

```mermaid
xychart-beta
    title "maojueshi008-cyber/maojueshi-relationship-mcp 星数(近 9 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-26"]
    y-axis "stars" 4 --> 17
    line [5, 8, 9, 11, 13, 14, 15, 16, 16]
```

2026-11-30 5 → 2026-12-26 16（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `fcec20fbc1a0` · [字段定义](../../DATASET.md)*
