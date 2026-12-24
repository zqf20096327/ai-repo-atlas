# wstierhout/ableton-live-mcp

⭐ 141 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/wstierhout/ableton-live-mcp) · [官网](https://abletonmcp.com) · 个人维护

**让 AI 助手通过 73 个 MCP 工具控制 Ableton Live**

一个 Model Context Protocol 服务器：在 Ableton Live 内运行 Remote Script 经本地 socket 暴露 Live API，并将其封装为带校验、逐工具文档与破坏性提示的 73 个类型化 MCP 工具，供 Claude、Cursor、Codex 等 MCP 客户端调用。功能覆盖传输/混音、MIDI 剪辑与音符编辑、设备与插件、编曲、节奏/和弦生成器、BS.1770-4 音频分析，以及在 Live 关闭时离线读取/对比 .als/.adg 文件。发布验证环境为 macOS + Live 12.4.16 + Python 3.10+；Windows 与 Live 11 兼容代码包含但未验证。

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

- 73 个合并类型化 MCP 工具，覆盖 11 个域组，可用 ABLETON_TOOLSETS 按需加载
- 音频分析：BS.1770-4 LUFS、真峰值、频谱、立体声相位，支持 8 种格式本地解码
- 离线工具可在 Live 关闭时读取、校验与 diff .als/.adg 工程文件
- 提供 5 个工作流 prompt 与服务器指令，向模型传授调用约定

## 适用场景

- 用自然语言让 AI 在 Ableton Live 中搭建、编辑、混音音轨
- 让具备视觉能力的 agent 查看频谱图并分析混响、音高轮廓
- 在 Live 关闭时离线检查和对比保存的 .als 工程文件

## 场景标签

 · 领域:音乐制作/AI 工具集成

## 证据(README 行号)

> L11: Control Ableton Live from an AI assistant. This is a Model Context Protocol (MCP)
> L17: A Remote Script runs inside Live and exposes the Live API over a local socket. The
> L18: MCP server turns that into typed, validated tools that an AI can call correctly,

## 星数曲线

```mermaid
xychart-beta
    title "wstierhout/ableton-live-mcp 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 96 --> 145
    line [100, 106, 108, 109, 111, 113, 114, 116, 118, 121, 125, 126, 127, 129, 133, 135, 136, 137, 140, 141, 141]
```

2026-11-25 100 → 2026-12-24 141（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `cb7e91c52d74` · [字段定义](../../DATASET.md)*
