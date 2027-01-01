# ds-hu/dsh-acp-paseo

⭐ 13 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/ds-hu/dsh-acp-paseo) · 个人维护 · 中文 README

**将 DeepSeek Harness 接入 Paseo 客户端的 ACP 插件**

该项目是一个插件，通过 Agent Client Protocol 把 DeepSeek Harness（DSH）作为 provider 接入 Paseo 客户端。功能包括逐 Token 流式输出与停止按钮、思考过程实时展示、跨 Profile 会话持久化与共享、应用内预设/模型/审批策略/沙箱切换，以及 DSH 交互式提问映射为 Paseo 原生问题卡片，并支持单次工具审批与 Paseo MCP 服务器。安装需在 DSH 的 acp-plus profile 添加 npm 包并安装 Paseo 插件，再在配置文件注册 provider。README 声明项目已停止维护，改用 dsh-tailcat-remote 插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐 Token 流式输出与即时停止控制
- 跨 Profile 会话持久化，会话与 DSH Web/TUI 共享
- 应用内切换模型、思考深度、审批策略、沙箱与计划模式
- DSH 提问映射为 Paseo 原生问题卡片（单选/多选/自由输入）

## 适用场景

- 在 Paseo 客户端中使用 DeepSeek Harness 运行编码 agent
- 重启后恢复跨 Profile 的 agent 会话
- 对工作区外的敏感操作做单次审批授权

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **DeepSeek Harness in Paseo.** Connect DeepSeek Harness to Paseo with real-time token streaming, in-app DSH preset s
> L20: This plugin delivers real-time token streaming, live reasoning inspection, cross-profile session persistence, in-ap
> L10: > **This project is no longer maintained.** Use the Remote Access plugin (`@ds-hu/dsh-tailcat-remote`) instead: it 

## 星数曲线

```mermaid
xychart-beta
    title "ds-hu/dsh-acp-paseo 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-31", "2027-01-01"]
    y-axis "stars" 12 --> 15
    line [14, 13, 13]
```

2026-12-02 14 → 2027-01-01 13（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3b9e99e46ecb` · [字段定义](../../DATASET.md)*
