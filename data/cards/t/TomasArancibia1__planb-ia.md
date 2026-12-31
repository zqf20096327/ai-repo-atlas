# TomasArancibia1/planb-ia

⭐ 6 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/TomasArancibia1/planb-ia) · 个人维护

**本地优先的编程助手：免费模型间自动故障切换**

完全运行在本机的聊天与编程 Agent，绑定 127.0.0.1:8765，面向付费编码助手额度用尽的开发者。关键机制：多提供商自动 failover（模型失败即切换列表中下一个）、审批门控的 Agent 模式（每次写文件/执行命令需确认 diff 与风险）、以不可信模型为前提的安全模型（SECURITY.md 逐项说明并测试）。敏感项目仅走本地 Ollama。Windows 11 有安装脚本，Linux 核心可用 uv 运行；界面当前为西班牙语，Windows 安装器标注为 beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多提供商自动故障切换与健康状态指示（绿/黄/红点）
- 审批门控 Agent：每次写入、编辑、命令显示 diff、理由与风险等级
- 敏感项目仅与本地 Ollama 通信
- 支持任意 OpenAI 兼容 API，可免改代码接入自定义 AI

## 适用场景

- 付费编码助手额度用尽时继续在项目内工作
- 敏感代码库要求全部推理留在本机
- 通过 MCP 与连接器让模型读取邮件、日历与本地办公文件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **A local, free-model fallback for when your Claude tokens run out.** Plan B is a chat and coding agent that runs en
> L19: - **Automatic failover across providers.** If a model fails before answering, Plan B moves to the next one on your 
> L20: - **An agent you can trust with your files.** The model proposes, you approve. Every write, edit and command shows 

## 星数曲线

```mermaid
xychart-beta
    title "TomasArancibia1/planb-ia 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-09 3 → 2026-12-31 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `1a9615b28313` · [字段定义](../../DATASET.md)*
