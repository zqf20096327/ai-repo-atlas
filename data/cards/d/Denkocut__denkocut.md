# Denkocut/denkocut

⭐ 53 · Rust · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/Denkocut/denkocut) · [官网](https://denkocut.com) · 组织维护

**本地优先的 AI 视频剪辑器：代理按转录文本剪辑口播视频**

面向口播视频、播客与教程的本地视频剪辑器，以转录文本为时间线：用户在聊天中说明意图或直接编辑转录文本，代理执行剪辑并附带理由，每条改动可单独撤销。剪辑、字幕、调色、B-roll 等操作经检查后落入 Changes 面板。同一引擎通过桌面应用、CLI 与 MCP 服务器对外提供，代理（Claude Code、Codex 等）可经 CLI/MCP 驱动。转录用本地 Whisper 或 Parakeet；本地功能免费，付费计划提供托管 AI。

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

- 转录文本即时间线，每条剪辑改动附理由并可单独撤销
- 代理经 CLI 或 MCP 服务器驱动同一剪辑引擎
- 本地 Whisper/Parakeet 逐词转录，本地运行无上传无遥测
- 导出支持 16:9/9:16/方形、4K、ProRes、SRT 字幕

## 适用场景

- 把一批口播素材自动剪成带字幕的成片
- 用 Claude Code/Codex 等代理批量清理停顿、口头语与重复条
- 本地离线环境下剪辑并保护素材隐私

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5:  A free, open-source, local-first video editor for talking-head videos, podcasts and tutorials.
> L32: DenkoCut turns a folder of talking-head takes into a finished, captioned video. Say what you want in the chat or ed
> L116: Other MCP clients run `denkocut mcp`. The Claude Code plugin adds editing skills. In the app, the built-in agent r

## 星数曲线

```mermaid
xychart-beta
    title "Denkocut/denkocut 星数(近 10 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 58
    line [3, 8, 9, 13, 14, 16, 36, 43, 48, 53]
```

2026-12-12 3 → 2026-12-22 53（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `5049593a24f6` · [字段定义](../../DATASET.md)*
