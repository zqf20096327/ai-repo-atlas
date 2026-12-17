# 0xPlaygrounds/rig

⭐ 9,485 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/0xPlaygrounds/rig) · [官网](https://rig.rs) · 组织维护

**面向 Rust 开发者的 LLM 应用库与终端编码 agent**

Rig 是一个 Rust 库（rig-core）与基于该库的终端编码 agent：库部分提供模型调用、工具注册、嵌入与向量检索、agent 构建、流式输出、语音会话等接口，模型提供方可通过改一行代码切换；编码 agent 将工具、命令、会话、登录和终端视图实现为 Bevy 插件，各部分可关闭、替换或新增，支持 /reload 热重建，并可通过 rig-bridge 插件复用其他编码 agent 的登录作为模型提供方。安装用 cargo，运行需 Rust 1.97.1+，支持 Linux/macOS 与 WASM。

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

- Rust 库提供补全、嵌入、转录、音频与图像模型接口
- 终端编码 agent 的组件均为 Bevy 插件，可拆卸替换
- rig-bridge 插件可复用 Claude Code/Codex 等的登录作为模型提供方
- rig-core 与 rig-agent 支持 WASM 构建

## 适用场景

- 在 Rust 项目中构建带工具调用与向量检索的 LLM 应用
- 在终端中运行可定制插件编码 agent
- 用脚本或另一 agent 通过 stdin/stdout 驱动 rig

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Rig is a harness: a Rust library for writing AI agents, and a coding agent built on top of it.
> L19: A terminal coding agent you can take apart. Its tools, commands, sessions,
> L72: Start with a model. Ask one question directly, keep a transcript with

## 星数曲线

```mermaid
xychart-beta
    title "0xPlaygrounds/rig 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 9136 --> 9496
    line [9166, 9180, 9190, 9203, 9214, 9219, 9240, 9265, 9280, 9289, 9306, 9312, 9333, 9352, 9374, 9388, 9392, 9399, 9406, 9416, 9424, 9428, 9432, 9441, 9463, 9466]
```

2026-11-18 9,166 → 2026-12-17 9,466（+300）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `02b0c177306a` · [字段定义](../../DATASET.md)*
