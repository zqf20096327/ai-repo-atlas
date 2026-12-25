# OrellBuehler/kerf

⭐ 19 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/OrellBuehler/kerf) · [官网](https://orellbuehler.github.io/kerf/) · 个人维护

**AI 可驱动的跨平台非破坏性视频编辑器，内置 MCP 服务器**

基于 Rust + Tauri 的跨平台桌面非编视频编辑器：时间线为源素材 EDL，导出前不重编码。核心机制是将编辑器同时暴露为 GUI 与 MCP 工具集，外部 agent（如 Claude 或任意 MCP 客户端）与 GUI 操作同一项目引擎，agent 的剪辑以提案形式暂存、经 diff 审查后可回退。无外部 agent 时可用内置助手，接用户自有 API key 或自建模型服务。功能覆盖多轨剪辑、转写与字幕、节拍对齐、防抖、调色、硬件加速导出等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内嵌 MCP 服务器，外部 LLM agent 通过工具直接驱动同一编辑引擎
- agent 剪辑以提案暂存，带 diff 审查、预览播放与可回退修订
- 所有构建内置转写（FFmpeg whisper filter 或 whisper.cpp，模型首次使用时下载）
- 导出前经 NVENC/QSV/VideoToolbox/AMF 真实测试编码验证硬件加速

## 适用场景

- 让 Claude 等 agent 分析素材并按指令粗剪、组接时间线
- 按转写文本剪辑：点击台词定位、删句并闭合空隙
- 横屏素材智能转竖屏并按 Reels/Shorts/TikTok 规范检查
- 按音乐节拍对齐整轨剪辑点并自动出字幕

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: ### The non-destructive video editor your AI can drive.
> L7: Kerf is a cross-platform desktop editor with an **embedded MCP server**, so an LLM
> L32: Plenty of tools bolt a chatbot onto a video editor. Kerf inverts that: the editor **is**

## 星数曲线

```mermaid
xychart-beta
    title "OrellBuehler/kerf 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-12-07", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-25"]
    y-axis "stars" 13 --> 20
    line [15, 14, 15, 17, 18, 19, 19]
```

2026-11-26 15 → 2026-12-25 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `6008f14ce2ea` · [字段定义](../../DATASET.md)*
