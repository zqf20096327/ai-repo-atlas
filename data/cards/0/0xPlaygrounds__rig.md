# 0xPlaygrounds/rig

⭐ 9,406 · Rust · MIT · 推送 2026-12-08 · [GitHub](https://github.com/0xPlaygrounds/rig) · [官网](https://rig.rs) · 组织维护

**Rust 库与终端编码 agent：模块化构建 LLM 应用**

提供两层能力：一是 Rust 库 rig-core，以统一接口接入 20 多家模型提供商，支持把普通 Rust 函数作为 agent 工具，提供补全、嵌入、转录、音频与图像模型接口，聚合十多种向量存储，支持流式输出与 OpenTelemetry GenAI 规范，rig-core 与 rig-agent 可编译为浏览器 WASM；二是在该库之上构建的终端编码 agent，其工具、命令、会话、登录与终端视图均为 Bevy 插件，可拆卸替换，通过 /reload 在会话不中断的情况下重建。经 cargo install 安装，运行于 Linux 与 macOS。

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

- 统一接口接入 20 多家模型提供商，切换提供商只需改模型行
- 终端编码 agent 以 Bevy 插件组织，各组件可拆卸、替换或增补
- 提供 JSON 行协议（rig --json）供脚本或其他 agent 驱动
- rig-core 与 rig-agent 支持编译为浏览器 WASM

## 适用场景

- 用 Rust 编写带工具调用与流式输出的 LLM agent
- 在终端运行可插件化定制的编码 agent
- 脚本或其他 agent 通过 stdin/stdout JSON 协议驱动编码 agent
- 以插件方式复用已有编码 agent 的登录与工具链

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Rig is a harness: a Rust library for writing AI agents, and a coding agent built on top of it.
> L54: One interface over more than 20 model providers. Give an agent a plain Rust
> L76: - Completion, embedding, transcription, audio and image models.

## 星数曲线

```mermaid
xychart-beta
    title "0xPlaygrounds/rig 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 9064 --> 9429
    line [9094, 9109, 9114, 9129, 9141, 9147, 9154, 9161, 9166, 9180, 9190, 9203, 9214, 9219, 9240, 9265, 9280, 9289, 9306, 9312, 9333, 9352, 9374, 9388, 9392, 9399, 9399]
```

2026-11-08 9,094 → 2026-12-08 9,399（+305）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d1cd1874bf9e` · [字段定义](../../DATASET.md)*
