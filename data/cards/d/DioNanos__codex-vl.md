# DioNanos/codex-vl

⭐ 17 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/DioNanos/codex-vl) · [官网](https://www.npmjs.com/package/@mmmbuto/codex-vl) · 个人维护

**OpenAI Codex CLI 的社区分支，为 Linux/Termux/macOS 加本地循环编排**

以 `codex-vl` 命令与官方 `codex` 并存安装的 Codex CLI 分支，保留上游 Codex 运行时模型，附加实验性工作流功能：会话内循环任务（/loop）、本地持久伴侣 Vivling 及其聊天通道（/vivling、/vl）、远程控制守护进程管理（/remote-control）、MCP 配置热重载（/mcp reload），以及基于 WebRTC 与内置 GStreamer 运行时的实时语音对话（/voice，Android 不可用）。面向在 Linux、Android/Termux 与 macOS 终端使用编码代理的开发者。仍处活跃开发阶段，Vivling 行为标注为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 与官方 codex 并存安装，不覆盖上游二进制
- /loop 会话级循环检查与后续任务编排
- 内置 GStreamer 私有运行时的 WebRTC 实时语音（macOS/glibc Linux）
- MCP 配置热重载，无需重启即可生效

## 适用场景

- 在 Termux/Android 上运行 Codex CLI 编码代理
- 让代理周期性检查长任务状态并执行后续操作
- 在不重启 CLI 的情况下增删改 MCP 服务器配置

## 场景标签

`编码 Agent` `语音 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Codex VL is a fork of OpenAI Codex that
> L12: The fork keeps the upstream Codex runtime model and adds a small set of

## 星数曲线

```mermaid
xychart-beta
    title "DioNanos/codex-vl 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-25", "2026-12-30"]
    y-axis "stars" 16 --> 19
    line [18, 17, 17]
```

2026-12-01 18 → 2026-12-30 17（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9ce0dea48287` · [字段定义](../../DATASET.md)*
