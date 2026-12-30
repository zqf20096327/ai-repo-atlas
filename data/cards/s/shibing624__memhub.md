# shibing624/memhub

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/shibing624/memhub) · [官网](https://shibing624.github.io/memhub/) · 个人维护 · 中文 README

**跨 18 种 AI 工具共享本地长期记忆的中枢与 Python SDK**

本地优先运行的个人记忆中枢：为 Claude Code、Codex、Cursor 等 18 种宿主工具维护一份共用的长期记忆，采用版本演化机制——新结论自动替代过期说法并保留历史链；将排障过程提炼为「症状→根因→关联文件」结构，项目规范随提问自动注入上下文，Agent 也可经 MCP 主动读写。支持 pip 安装与 CLI（scan 导入历史、ui 可视化管理），多设备经私有 Git/iCloud/SSH 同步增量变更，检索只查本机。配置需填入任意 OpenAI 兼容模型的密钥。Apache 2.0 协议，Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 18 种宿主工具共享同一份版本演化记忆，支持增量扫描导入历史会话
- 排障经验提炼为「报错症状→根因与解法→关联文件」，文件改名/切分支时提醒核实
- 多端仅同步压缩增量，接收端零模型调用；支持私有 Git / iCloud / SSH 同步
- 提供 Python SDK、MCP 服务与多租户 REST API 三种接入形式

## 适用场景

- 在多个 AI 编码工具间共享项目规范与个人偏好，避免重复交代
- 沉淀修 Bug 的排障方案，下次遇到同类问题自动召回
- 多台电脑间同步个人记忆库且数据留在本地
- 为自有 Agent 应用嵌入长期记忆能力（SDK/MCP/REST）

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  跨 18 种 AI 工具共享的本地个人记忆中枢 &amp; Python 记忆 SDK
> L117: 核心记忆引擎可作为独立 Python SDK、MCP 服务或多租户 REST API 嵌入自有 Agent 与应用：
> L33: `memhub` 不做「工具调用流水账」，而是为你维护一份**自动更新状态、提炼排障方案、跨工具跨设备通用**的本地长期记忆：

## 星数曲线

```mermaid
xychart-beta
    title "shibing624/memhub 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-19", "2026-12-26", "2026-12-30"]
    y-axis "stars" 14 --> 21
    line [15, 16, 17, 18, 20]
```

2026-12-01 15 → 2026-12-30 20（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `47dba5fd44d5` · [字段定义](../../DATASET.md)*
