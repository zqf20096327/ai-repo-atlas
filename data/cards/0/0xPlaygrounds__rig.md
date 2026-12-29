# 0xPlaygrounds/rig

⭐ 9,560 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/0xPlaygrounds/rig) · [官网](https://rig.rs) · 组织维护

**Rust 库+终端编码 Agent：模块化构建 LLM 应用**

Rig 是一个 Rust 库（rig-core/rig-agent）以及基于该库构建的终端编码 Agent。库部分提供模型调用、工具授予（with_tool）、Agent 构建、嵌入与向量检索、流式输出、WASM 构建等能力，通过更换一行模型代码切换 provider；Agent 部分以 Bevy 插件形式组织工具、命令与会话，可装卸替换，支持 subagents、JSON 协议供脚本驱动，并可通过 rig-bridge 插件复用其他编码 Agent 的登录作为模型提供方。需 Rust 1.97.1+，运行于 Linux/macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 库提供 chat/tools/embedding/vector store/流式等 LLM 应用构建接口
- 编码 Agent 的工具/命令/会话均为可拆卸的 Bevy 插件，/reload 热重建
- rig-bridge 插件可复用 Claude Code、Codex、Copilot CLI 等作为模型提供方
- rig-core 与 rig-agent 支持 WASM 构建，遵循 OpenTelemetry GenAI 规范

## 适用场景

- 在 Rust 中开发带工具调用的 LLM 应用与 Agent
- 在终端使用可定制插件结构的编码 Agent
- 为 Agent 配置向量检索与嵌入索引
- 通过 JSON 协议把编码 Agent 接入脚本或其他 Agent 驱动

## 场景标签

`编码 Agent` `Agent 框架` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Rig is a harness: a Rust library for writing AI agents, and a coding agent built on top of it.
> L60: ## The library
> L64: Switch providers by changing the model line.

## 星数曲线

```mermaid
xychart-beta
    title "0xPlaygrounds/rig 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 9288 --> 9584
    line [9312, 9333, 9352, 9374, 9388, 9392, 9399, 9406, 9416, 9424, 9428, 9432, 9441, 9463, 9466, 9485, 9491, 9492, 9498, 9515, 9525, 9530, 9536, 9545, 9555, 9560, 9560]
```

2026-11-30 9,312 → 2026-12-29 9,560（+248）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `35bd631ce9c7` · [字段定义](../../DATASET.md)*
