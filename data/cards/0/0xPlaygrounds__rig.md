# 0xPlaygrounds/rig

⭐ 9,428 · Rust · MIT · 推送 2026-12-12 · [GitHub](https://github.com/0xPlaygrounds/rig) · [官网](https://rig.rs) · 组织维护

**Rust 开发者构建模块化 LLM 应用与终端 coding agent 的框架**

提供两部分：rig-core 库以统一接口接入 20+ 模型提供商，支持将 Rust 函数作为工具、流式输出、类型化 hooks、向量存储、嵌入/转录/音频/图像模型，并遵循 OpenTelemetry GenAI 约定；在此之上构建终端 coding agent，其工具、命令、会话等均为 Bevy 插件，可拆卸替换，支持 /reload 热重建、JSON 协议被外部脚本驱动。cargo 安装，运行于 Linux/macOS，需 Rust 1.97.1+。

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

- 统一接口接入 20+ 模型提供商，换提供商仅改一行模型代码
- 终端 coding agent 以 Bevy 插件组织，各组件可关闭、替换或扩展
- rig-bridge 插件可用 Claude Code、Codex、Copilot CLI 等作为模型提供方，无需 API key
- rig-core 与 rig-agent 支持 browser WASM 构建

## 适用场景

- 用 Rust 编写带工具调用与流式输出的 LLM agent
- 在终端运行可定制、可插件化扩展的 coding agent
- 通过 stdin/stdout JSON 协议让脚本或其他 agent 驱动 rig

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Rig is a harness: a Rust library for writing AI agents, and a coding agent built on top of it.
> L60: One interface over more than 20 model providers. Give an agent a plain Rust
> L17: ## The coding agent

## 星数曲线

```mermaid
xychart-beta
    title "0xPlaygrounds/rig 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 9113 --> 9452
    line [9141, 9147, 9154, 9161, 9166, 9180, 9190, 9203, 9214, 9219, 9240, 9265, 9280, 9289, 9306, 9312, 9333, 9352, 9374, 9388, 9392, 9399, 9406, 9416, 9424]
```

2026-11-13 9,141 → 2026-12-12 9,424（+283）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `57a7b05ea4c2` · [字段定义](../../DATASET.md)*
