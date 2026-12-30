# leancodepl/tandem

⭐ 15 · Dart · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/leancodepl/tandem) · [官网](https://pub.dev/packages/tandem) · 组织维护

**让 AI agent 与用户协作操作既有 Flutter 界面的 Flutter 包**

Tandem 是一个 Flutter 包：开发者在屏幕状态类中声明 agent 可读取的数据与可调用的方法，包仅发送清单内容并只运行清单方法，标记需审批的调用会等待用户确认。agent 可通过自建后端经 AG-UI 协议连接，或通过 Firebase AI Logic 连接 Gemini；无后端时可用编码 agent（如 Claude Code）经调试桥接入。通过 GenUI，agent 以 A2UI 组件绘制由开发者 widget 目录构成的视图。要求 Dart 3.13/Flutter 3.47 以上，当前为 0.x 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 屏幕状态类声明 agent 可见数据与可调用方法，未列出的内容不暴露
- 标记审批的调用等待用户确认，依赖值变化会使审批请求失效
- agent 经 AG-UI 协议连自建后端，或经 Firebase AI Logic 连 Gemini
- agent 以 A2UI 组件绘制开发者 widget 目录中的视图，显示前经校验

## 适用场景

- 在银行 App 的转账表单上让 agent 代填并等用户审批
- 用编码 agent 在调试时对现有屏幕执行自然语言操作
- 为 App 用户在聊天或按钮后接入应用内 agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: Tandem lets an AI agent work with the user on a screen of your Flutter app. The screen's state class lists the data
> L18: The agent runs on your backend, which keeps the model's API key, and the app talks to it over AG-UI, an open protoc

## 星数曲线

```mermaid
xychart-beta
    title "leancodepl/tandem 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-16", "2026-12-30"]
    y-axis "stars" 10 --> 16
    line [11, 12, 13, 14, 15, 15]
```

2026-12-01 11 → 2026-12-30 15（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0d833c749d2a` · [字段定义](../../DATASET.md)*
