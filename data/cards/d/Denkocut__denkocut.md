# Denkocut/denkocut

⭐ 36 · Rust · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/Denkocut/denkocut) · [官网](https://denkocut.com) · 个人维护

**口播视频创作者的 AI 剪辑工具：agent 经 CLI/MCP 自动剪出成片**

DenkoCut 将口播素材文件夹转为带字幕的成品视频：先分析镜头的词级时间戳、停顿、口头语与重复镜头，再由 agent 通过 CLI 或 MCP 服务执行剪辑，每次修改附理由且可撤销。同一引擎以桌面应用（Tauri/React）、CLI 和 MCP 三种形态提供；转写支持本地 Whisper 或 Parakeet；内置 agent 可接 Claude、OpenRouter、Ollama、LM Studio、llama.cpp。Windows 提供 PowerShell 安装脚本，macOS 提供 .dmg，源码构建需 Rust、Node.js 22+、pnpm、FFmpeg 与 whisper.cpp。本地功能免费、AGPL-3.0，付费计划提供托管 AI 与分享链接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一引擎供人（桌面应用）与 agent（CLI、MCP）共用
- 词级转写时间戳驱动的剪辑，稿件即时间线
- 每次修改附理由与撤销记录，项目为可 diff 的纯 JSON
- 本地转写（Whisper/Parakeet），无上传、无遥测

## 适用场景

- 把一文件夹口播素材一键清理停顿、口头语并输出带字幕成片
- 让 Claude Code 等 agent 通过 MCP 执行剪辑操作
- 将横版口播转为跟随人脸的 9:16 竖版并烧录字幕

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L32: DenkoCut turns a folder of talking-head takes into a finished, captioned video. Say what you want in the chat or ed
> L40: - **One engine for people and agents:** the app, the CLI and MCP.
> L116: Other MCP clients run `denkocut mcp`. The Claude Code plugin adds editing skills. In the app, the built-in agent r

## 星数曲线

```mermaid
xychart-beta
    title "Denkocut/denkocut 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 39
    line [3, 8, 9, 13, 14, 16, 36]
```

2026-12-12 3 → 2026-12-19 36（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `66e19e930144` · [字段定义](../../DATASET.md)*
