# Alllynnn/feishu-ai-avatar

⭐ 4 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Alllynnn/feishu-ai-avatar) · 个人维护 · 中文 README

**飞书消息统一入口的多 Agent 分派协作开源模板**

以飞书为唯一入口的本地守护框架与协作规范模板：通过 LarkAgentX（WebSocket 只读接收）与官方 lark-cli 双引擎收发消息，前台轻路由识别意图后将任务派发给绑定真实代码仓的多专职 Agent 线程执行。内置三道 live_chat_guard 防止 AI 抢话、双层 decision_gate 消息门控（未配 API Key 时走 0ms 规则）、红绿灯三级权限表与表情快捷审批。需 Python 3.10+ 与本地 LarkAgentX，支持 macOS/Linux/Windows。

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

- 三道 live_chat_guard 硬拦截：主人开口后 AI 静默退出
- 红绿灯三级权限表（绿灯自动执行/黄灯弹卡拍板/红灯锁死）
- 支持 T3 Code / Claude Code / Codex / 自定义 Webhook Agent 接入
- 表情回复快捷审批与多消息防抖合并状态机

## 适用场景

- 把飞书群的报错与需求自动分派给本地 Coding Agent 处理
- 团队需要 AI 改码前按权限级别人工审批
- 在飞书群聊中避免 AI 与真人抢话

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L18: 这套开源模板将真实高频工作流（单日稳定承载 170+ 条真实消息）抽象成**零硬编码、完全配置驱动、开箱即用**的本地守护框架与协作规范，支持 **T3 Code / Claude Code / Codex / 任意自定义 Web
> L126: 本框架通过标准 JSON + `HMAC-SHA256` 签名 Webhook 与本地 CLI 完全解耦（完整说明见 docs/architecture.md）：
> L31: - **轻路由 · 重执行（不串台、不越聊越傻）**：前台总控只花 10～20 秒识别意图和归属项目，把重活派给绑定真实代码仓的独立专职线程；群话题自动按 `topic:*` 绑定复用，P2P 私聊动态按上下文分流绝不死绑。

## 星数曲线

```mermaid
xychart-beta
    title "Alllynnn/feishu-ai-avatar 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-10 4 → 2026-12-11 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `f91374d95a95` · [字段定义](../../DATASET.md)*
