# 0xPlaygrounds/rig

⭐ 9,545 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/0xPlaygrounds/rig) · [官网](https://rig.rs) · 组织维护

**Rust 库与终端编码 agent，用于构建模块化 LLM 应用**

包含两部分：一个 Rust 库（rig-core），支持直接提问、对话、工具调用、嵌入与向量检索、结构化抽取、流式输出、语音会话等；以及基于该库的终端编码 agent，其工具、命令、会话与终端视图均实现为 Bevy 插件，可拆卸替换，支持 /reload 热重建、JSON 行协议供脚本驱动、可选子 agent，并可通过 rig-bridge 插件接入其他编码 agent 作为模型提供方。库与 agent 均通过 cargo 分发，支持 WASM 构建。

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

- Rust 库形式提供 LLM 应用构建：chat、工具调用、嵌入索引、类型化抽取
- 终端编码 agent 以 Bevy 插件架构组织，组件可开关/替换/热重载
- JSON 行 stdin/stdout 协议可供脚本或其他 agent 驱动
- 支持 completion、embedding、transcription、audio、image 多类模型接口

## 适用场景

- 在 Rust 项目中接入多家模型提供商构建 agent 应用
- 在终端里运行可定制插件化编码 agent
- 通过脚本或另一个 agent 以 JSON 协议驱动编码任务

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Rig is a harness: a Rust library for writing AI agents, and a coding agent built on top of it.
> L61: Switch providers by changing the model line.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `bbfe9d500e49` · [字段定义](../../DATASET.md)*
