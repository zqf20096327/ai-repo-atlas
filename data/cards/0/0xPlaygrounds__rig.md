# 0xPlaygrounds/rig

⭐ 9,589 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/0xPlaygrounds/rig) · [官网](https://rig.rs) · 组织维护

**Rust 的 LLM 应用库与终端编程 agent**

rig 提供两层：一是 Rust 库（rig-core），以统一接口接入 20 多个模型提供商，支持把普通 Rust 函数作为 agent 工具、切换提供商只需改一行模型代码；二是在此库之上构建的终端编程 agent，其工具、命令、会话、登录与终端视图均为 Bevy 插件，可单独关闭、替换或新增，`/reload` 在会话持续时重建 agent。支持流式输出、JSON 行协议供脚本驱动，可选 rig-bridge 插件复用既有编程 agent 的登录凭证作为模型来源。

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

- 20 多个模型提供商的统一接口，切换提供商只需改模型行
- 编程 agent 各组件为 Bevy 插件，可关闭/替换/新增并热重载
-  dozen vector stores 统一接口，支持 completion/embedding/transcription/audio/image 模型
- rig-core 与 rig-agent 可构建为浏览器 WASM

## 适用场景

- 在 Rust 项目中构建带工具调用的 LLM agent
- 通过 stdin/stdout JSON 行协议让脚本或其他 agent 驱动编程 agent
- 按 Cargo feature 按需启用向量库、本地模型与记忆集成

## 场景标签

`Agent 框架` `编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Rig is a harness: a Rust library for writing AI agents, and a coding agent built on top of it.
> L54: One interface over more than 20 model providers. Give an agent a plain Rust
> L76: - Completion, embedding, transcription, audio and image models.

## 星数曲线

```mermaid
xychart-beta
    title "0xPlaygrounds/rig 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9354 --> 9603
    line [9374, 9388, 9392, 9399, 9406, 9416, 9424, 9428, 9432, 9441, 9463, 9466, 9485, 9491, 9492, 9498, 9515, 9525, 9530, 9536, 9545, 9555, 9560, 9574, 9579, 9583, 9583]
```

2026-12-04 9,374 → 2027-01-02 9,583（+209）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7bed14c0366c` · [字段定义](../../DATASET.md)*
