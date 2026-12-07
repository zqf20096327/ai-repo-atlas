# HugoXK/daythread

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/HugoXK/daythread) · 个人维护 · 中文 README

**本地优先、可审计的个人 AI agent 参考实现**

以 Python 3.9+ 标准库实现的全本地个人 agent 参考基线：结构化记忆（来源/置信度/冲突检测/FTS5 检索）、DAG 计划运行时（审批门/重试/检查点/撤销）、防篡改哈希链账本、主动性行为预算、MCP 客户端与服务端、OAuth2 连接器（Google/微软日历邮件、飞书）、AES-GCM 密钥库、E2EE 多端同步与自托管中继、仅绑定 127.0.0.1 的本地 HTTP API。附 SwiftUI macOS 原生壳与 Tauri v2 跨平台壳。核心运行零第三方依赖，模型输出经网关接入 OpenAI 兼容 provider 或本地确定性 provider。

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

- 计划运行时含审批门、幂等键、检查点、多步撤销与执行预算
- 防篡改账本：SHA-256 哈希链的运行步骤，可用命令校验
- MCP 客户端与服务端双实现，工具调用默认过审批门
- OAuth2+PKCE 连接器与 E2EE 同步，密钥仅存本地

## 适用场景

- 在本地管理日常记忆、计划与日历邮件连接器
- 通过审批门控制 agent 对外部动作的执行
- 搭建多设备间端到端加密的 agent 数据同步
- 审计与移植 agent 安全机制到其他实现

## 场景标签

`Agent 框架` `Agent 记忆` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: Daythread is a **local-first personal agent reference implementation**: living
> L108: python3 -m daythread ask "what should I focus on?"
> L42: - **Model gateway**: pluggable providers, local deterministic provider,

## 星数曲线

```mermaid
xychart-beta
    title "HugoXK/daythread 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-07"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `f15a31433f06` · [字段定义](../../DATASET.md)*
