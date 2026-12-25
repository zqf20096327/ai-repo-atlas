# Transilent/Better-Vocaloid-Workflow-Assistant

⭐ 41 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Transilent/Better-Vocaloid-Workflow-Assistant) · 个人维护 · 中文 README

**歌声合成流程桌面工作台，附带本地 MCP 服务器供 AI agent 调用**

面向 Windows 的歌声合成工作台，将人声/伴奏分离、歌词听写与对齐、音高与时长调校、批量填词、合唱修复、16 轨混音、PV 视频交付与 16+ 种歌声编辑器工程格式互转整合到一个工作区；不捆绑商业歌声库或合成引擎，最终渲染仍在 Synthesizer V、VOCALOID、OpenUtau、TuneLab、ACE Studio 等编辑器中完成。另内置本地 stdio MCP 服务器（10 个工具），供 Claude Code、Codex、Cursor 等支持 MCP 的 agent 检查、转换与导出工程。仅支持 Windows 10/11 x64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 stdio MCP 服务器，提供 10 个工具含检查点与撤销机制
- 16+ 种歌声编辑器工程格式读取与互转（SVP/USTX/VPR/ACEP 等）
- 主唱/和声/伴奏分离，4 种和声修复策略，切换零模型重跑
- 自动硬件检测（CUDA/DirectML/WebGPU/CPU）与离线组件管理器

## 适用场景

- 制作翻唱曲目时批量完成分离、听写与填词流程
- 在多个歌声编辑器之间转换工程文件
- 让支持 MCP 的 AI agent 代为检查、调校和导出歌声工程
- 多轨混音与 PV 成片交付

## 场景标签

 · 领域:音乐制作/音频工具

## 证据(README 行号)

> L44:  - Automatic tempo estimation, note transcription, reference pitch extraction, independent MIDI shared-note suppres
> L63:  - Read and convert across **16+ formats**: `SVP` (SV1/SV2), `USTX`, `VPR`, `VPRX`, `VSQX`, `ACEP` (including pitch
> L87: VWA ships with a local **stdio MCP server** (`src/vwa/mcp/server.py`, 10 tools including song-level `song_ops`, `co

## 星数曲线

```mermaid
xychart-beta
    title "Transilent/Better-Vocaloid-Workflow-Assistant 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 39 --> 42
    line [40, 41, 41]
```

2026-12-23 40 → 2026-12-25 41（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `0a6fbfed2d44` · [字段定义](../../DATASET.md)*
