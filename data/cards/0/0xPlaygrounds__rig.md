# 0xPlaygrounds/rig

⭐ 9,463 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/0xPlaygrounds/rig) · [官网](https://rig.rs) · 组织维护

**Rust 的 LLM 应用开发库与可拆装终端编码 Agent**

Rig 包含两部分：一是 Rust 库，提供聊天、工具调用、嵌入批处理、向量检索、流式输出、多模态补全等接口，通过更换 model 行切换 provider，向量存储、本地模型等以 Cargo features 形式集成；二是基于 Bevy 插件体系构建的终端编码 Agent，其工具、命令、会话等均为可关闭、替换或新增的插件，支持子代理、rig-bridge 桥接其他编码 Agent 作为模型提供方。原生目标支持 WASM 构建，Linux/macOS 需 Rust 1.97.1+。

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

- Rust 库形式提供模型调用、typed tools、嵌入与向量检索统一接口
- 编码 Agent 的工具/命令/会话均为 Bevy 插件，可 /reload 热重建
- rig-bridge 插件可复用 Claude Code/Codex/Copilot CLI 等的登录作模型提供方
- rig-core 与 rig-agent 支持 browser WASM，含 OpenTelemetry GenAI 埋点

## 适用场景

- 在 Rust 项目中构建带工具调用与流式输出的 LLM 应用
- 用终端编码 Agent 修复失败测试并输出 JSON 事件供脚本驱动
- 通过子代理并行分配 worktree 任务并汇总报告
- 接入向量存储做文档嵌入检索

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Rig is a harness: a Rust library for writing AI agents, and a coding agent built on top of it.

## 星数曲线

```mermaid
xychart-beta
    title "0xPlaygrounds/rig 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 9131 --> 9493
    line [9161, 9166, 9180, 9190, 9203, 9214, 9219, 9240, 9265, 9280, 9289, 9306, 9312, 9333, 9352, 9374, 9388, 9392, 9399, 9406, 9416, 9424, 9428, 9432, 9441, 9463]
```

2026-11-17 9,161 → 2026-12-16 9,463（+302）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `9d3021785540` · [字段定义](../../DATASET.md)*
