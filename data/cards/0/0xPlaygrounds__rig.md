# 0xPlaygrounds/rig

⭐ 9,545 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/0xPlaygrounds/rig) · [官网](https://rig.rs) · 组织维护

**Rust 的 LLM 应用库与可拆装终端编码 agent**

提供两部分：一个 Rust 库（rig-core），支持多 provider 的补全、嵌入、转录与图像生成调用，可用 Rust 函数注册为工具，内置内存索引、十几种向量存储接口、流式输出、外部工具调用与 OpenTelemetry GenAI 支持，rig-core/rig-agent 可编译为浏览器 WASM；以及建立在该库上的终端编码 agent，其工具、命令、会话、登录与终端视图均为 Bevy 插件，可单独关闭或替换，/reload 热重建。通过 rig-bridge 插件可复用其他编码 agent 的登录作为模型来源。Linux/macOS 运行，需 Rust 1.97.1+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 库支持补全、嵌入、转录、音频与图像生成多类模型调用
- 向量存储统一接口，十余种后端以 Cargo feature 启用
- 编码 agent 的组件均为 Bevy 插件，可拆卸替换并热重载
- rig-bridge 可将其他编码 agent 的登录作为模型 provider

## 适用场景

- 用 Rust 编写带工具调用与流式输出的 LLM agent
- 本地/内存向量检索与文档嵌入索引
- 在终端使用可插件化定制的编码 agent
- 为脚本或外部 agent 提供 JSON 行协议驱动接口

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Rig is a harness: a Rust library for writing AI agents, and a coding agent built on top of it.
> L60: ## The library
> L64: Switch providers by changing the model line.

## 星数曲线

```mermaid
xychart-beta
    title "0xPlaygrounds/rig 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9254 --> 9571
    line [9280, 9289, 9306, 9312, 9333, 9352, 9374, 9388, 9392, 9399, 9406, 9416, 9424, 9428, 9432, 9441, 9463, 9466, 9485, 9491, 9492, 9498, 9515, 9525, 9530, 9536, 9545]
```

2026-11-27 9,280 → 2026-12-26 9,545（+265）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f73f89119085` · [字段定义](../../DATASET.md)*
