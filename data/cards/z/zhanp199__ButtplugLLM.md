# zhanp199/ButtplugLLM

⭐ 11 · Python · BSD-3-Clause · 推送 2026-08-06 · [GitHub](https://github.com/zhanp199/ButtplugLLM) · 个人维护 · 中文 README

**本地 LLM 角色扮演聊天并通过 Buttplug 协议控制亲密硬件**

面向 18+ 成人用户的本地应用：浏览器多会话聊天 UI 连接本地 LLM（LM Studio 等 OpenAI 兼容端点），模型通过内联标记或 function-calling 在回复流中触发设备命令（振动/图案/停止），经 FastMCP 服务器与 buttplug-py 送达 Intiface Central。内置人设构建器、振动图案模板（LLM 与手动面板共用），安全层独立于 LLM：紧急停止、安全词、强度/时长上限、看门狗超时。需 Python 3.10+ 与已启动的 Intiface Central，无硬件可用模拟设备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 在流式回复中以内联 [[vibrate]]/[[pattern]]/[[stop]] 标记实时控制设备
- 独立 FastMCP 服务器暴露设备与图案工具，可被任意 MCP 客户端（如 Claude Desktop）复用
- 独立于 LLM 的多层安全：紧急停止、安全词、强度/时长钳制、看门狗
- prompt 模式无需模型支持 tool-calling，兼容任意本地模型

## 适用场景

- 与本地 LLM 角色扮演并让模型实时驱动设备模式
- 用 Claude Desktop 等任意 MCP 客户端复用设备控制工具
- 无实体硬件时通过 Intiface 模拟设备体验与调试
- 通过手动控制面板与图案模板直接操作设备

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: > **AI roleplay that controls your toys.** Chat with a **local LLM** that plays a
> L19:    └── OpenAI client ──▶  local LLM (LM Studio / any OpenAI-compatible server)
> L28: - **The LLM controls the device** by emitting inline commands that fire the moment

## 星数曲线

```mermaid
xychart-beta
    title "zhanp199/ButtplugLLM 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-12 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `a160400494a0` · [字段定义](../../DATASET.md)*
