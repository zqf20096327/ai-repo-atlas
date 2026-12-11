# 0xPlaygrounds/rig

⭐ 9,416 · Rust · MIT · 推送 2026-12-10 · [GitHub](https://github.com/0xPlaygrounds/rig) · [官网](https://rig.rs) · 组织维护

**给 Rust 开发者写 LLM 应用与终端编码 agent 的库**

Rig 是一个 Rust 库（harness），用于编写 AI agent，并在此库之上构建了一个终端编码 agent。库的部分提供统一接口接入 20 多个模型提供商，支持将 Rust 函数作为工具、切换提供商只需改模型行；另有十多个向量存储统一接口、带工具/流式/类型化钩子的 agent、补全/嵌入/转录/音频/图像模型、OpenTelemetry GenAI 规范，rig-core 与 rig-agent 可构建为浏览器 WASM。编码 agent 的工具、命令、会话、登录与终端视图均为 Bevy 插件，可关停、替换或增删，/reload 在会话保持时重建；运行于 Linux/macOS，需 Rust 1.97.1 或更新。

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

- 统一接口接入 20 多个模型提供商，改模型行即可切换
- agent 工具/命令/会话/登录均为 Bevy 插件，/reload 热重建且会话不中断
- 十多个向量存储统一接口；补全、嵌入、转录、音频与图像模型支持
- rig-bridge 插件可用 Claude Code、Codex 等程序的自身登录作为模型提供方

## 适用场景

- 用 Rust 编写模块化、可扩展的 LLM 应用
- 以插件方式定制自己的终端编码 agent
- 通过 stdin/stdout JSON 协议让脚本或其他 agent 驱动 rig

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Rig is a harness: a Rust library for writing AI agents, and a coding agent built on top of it.
> L59: One interface over more than 20 model providers. Give an agent a plain Rust

## 星数曲线

```mermaid
xychart-beta
    title "0xPlaygrounds/rig 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 9101 --> 9444
    line [9129, 9141, 9147, 9154, 9161, 9166, 9180, 9190, 9203, 9214, 9219, 9240, 9265, 9280, 9289, 9306, 9312, 9333, 9352, 9374, 9388, 9392, 9399, 9406, 9416, 9416]
```

2026-11-12 9,129 → 2026-12-11 9,416（+287）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `864b7a960e57` · [字段定义](../../DATASET.md)*
