# bariswha/losslesscut-mcp

⭐ 15 · JavaScript · MIT · 推送 2026-11-22 · [GitHub](https://github.com/bariswha/losslesscut-mcp) · [官网](https://github.com/bariswha/losslesscut-mcp) · 个人维护

**让 Claude 等 AI 助手看视频并用 LosslessCut 无损剪辑的 MCP server**

一个 MCP server：用 FFmpeg 在本地分析媒体（帧、场景、静音、响度、关键帧），并通过 LosslessCut 的本地 HTTP API 控制其加载片段与无损导出，剪辑不经重编码。提供约 30 个 MCP 工具，包括接触表预览、场景/静音/黑场检测、SRT/VTT 字幕转片段、135 个白名单键盘动作及多文件批量导出。要求 LosslessCut 3.70+（以 --http-api 启动）、Node.js 20+、PATH 上的 FFmpeg/FFprobe 及支持 stdio 的 MCP 客户端。安全方面仅本机 127.0.0.1 通信、路径校验、动作白名单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FFmpeg 本地媒体分析：接触表、逐帧查看、场景/静音/黑场/响度检测
- 通过 LosslessCut HTTP API 控制加载片段与无损导出，支持批量导出与字幕转片段
- 135 个白名单键盘动作，危险动作被屏蔽
- 仅本机通信、无遥测、路径绝对且校验、参数不经 shell

## 适用场景

- 用自然语言让助手找场景切换点并剪出片段
- 批量去除视频中的静音停顿后导出
- 按字幕内容定位台词并裁剪片段
- 多个视频统一导出指定时间段

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: An MCP server that looks at your media with FFmpeg (frames, scenes, silence, loudness, keyframes)
> L6: and drives LosslessCut through its local HTTP API. Ask *"keep the colour bars and the last 3 seconds and export them
> L57: - An MCP client: Claude Desktop, Claude Code, or any other client that supports stdio servers

## 星数曲线

```mermaid
xychart-beta
    title "bariswha/losslesscut-mcp 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-20", "2027-01-01"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-03 13 → 2027-01-01 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `13c9cd878bf9` · [字段定义](../../DATASET.md)*
