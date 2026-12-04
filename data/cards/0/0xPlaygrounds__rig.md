# 0xPlaygrounds/rig

⭐ 9,374 · Rust · MIT · 推送 2026-12-03 · [GitHub](https://github.com/0xPlaygrounds/rig) · [官网](https://rig.rs) · 组织维护

**Rust 开发者的 LLM 应用构建库与终端编码 agent**

Rig 提供 Rust 库与 CLI 两个部分：库侧将 20+ 模型提供方与十余种向量存储统一到单一接口，支持带工具、流式输出与类型化 hook 的 agent，覆盖 completion、embedding、transcription、音频与图像模型，并遵循 OpenTelemetry GenAI 规范，rig-core 与 rig-agent 可构建为浏览器 WASM。CLI 侧的 rig 是基于该库的终端编码 agent，其工具、命令、会话、登录与终端视图均以插件形式实现，可关闭、替换或扩展，支持通过 Bevy 插件机制扩展。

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

- 20+ 模型提供方与十余种向量存储统一接口
- agent 支持工具调用、流式输出与类型化 hook
- 编码 agent 的工具/命令/会话/终端视图均为插件，可替换扩展
- rig-core 与 rig-agent 支持浏览器 WASM 构建

## 适用场景

- 用 Rust 构建 ILM 应用
- 终端内运行可插件化扩展的编码 agent
- 为应用接入多种模型与向量库

## 场景标签

`Agent 框架` `编码 Agent` `模型网关` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L8: Rig is a Rust library for building applications on large language models.
> L54: Rig puts over 20 model providers and a dozen vector stores behind one
> L31: Its tools, commands, sessions, sign-in and terminal view are each a plugin,

## 星数曲线

```mermaid
xychart-beta
    title "0xPlaygrounds/rig 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 8922 --> 9415
    line [9029, 9035, 8963, 9094, 9109, 9114, 9129, 9141, 9147, 9154, 9161, 9166, 9180, 9190, 9203, 9214, 9219, 9240, 9265, 9280, 9289, 9306, 9312, 9333, 9352, 9374]
```

2026-11-01 9,029 → 2026-12-04 9,374（+345）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `7908670de20c` · [字段定义](../../DATASET.md)*
