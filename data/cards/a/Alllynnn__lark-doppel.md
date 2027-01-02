# Alllynnn/lark-doppel

⭐ 10 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Alllynnn/lark-doppel) · 个人维护 · 中文 README

**以飞书为统一入口的多 Agent 协作开源模板**

将飞书群/私聊消息统一收单并分诊给多个绑定本地代码仓的专职 Agent 的配置驱动框架：LarkAgentX 只读接收 WebSocket 消息入 SQLite，守护进程常驻多通道监听与断点补齐；通过红绿灯权限表界定 Agent 自动执行/人工拍板/禁止动作边界，三道 live_chat_guard 在用户本人开口时拦截 AI 回复，Layer-1 规则门控无需 API Key 即可运行。支持 T3 Code/Claude Code/Codex/自定义 Webhook Agent 通过 HMAC 签名接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 飞书统一收单 + 轻路由分诊 + 多专职 Agent 线程执行
- 红绿灯权限表：绿灯全自动、黄灯审批、红灯锁死
- 三道 live_chat_guard 硬拦截，用户开口即静默
- 表情回复快捷审批与消息防抖合并状态机

## 适用场景

- 在飞书群里直接派发报错截图让 Agent 查码改码
- 用表情回复审批 PR 合入、发布等关键操作
- 多个本地项目通过话题绑定由不同 Agent 跟进

## 场景标签

`多智能体` `编码 Agent` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L18: 这套开源模板将真实高频工作流（单日稳定承载 170+ 条真实消息）抽象成**零硬编码、完全配置驱动、开箱即用**的本地守护框架与协作规范，支持 **T3 Code / Claude Code / Codex / 任意自定义 Web
> L128: 本框架通过标准 JSON + `HMAC-SHA256` 签名 Webhook 与本地 CLI 完全解耦（完整说明见 docs/architecture.md）：

## 星数曲线

```mermaid
xychart-beta
    title "Alllynnn/lark-doppel 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-24", "2026-12-25", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 11
    line [4, 5, 6, 8, 9, 10, 10]
```

2026-12-12 4 → 2027-01-02 10（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `ca71591fb055` · [字段定义](../../DATASET.md)*
