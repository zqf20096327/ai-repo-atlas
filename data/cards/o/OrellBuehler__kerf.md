# OrellBuehler/kerf

⭐ 19 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/OrellBuehler/kerf) · [官网](https://orellbuehler.github.io/kerf/) · 个人维护

**给剪辑者与 AI Agent 用的非破坏性视频/音频编辑器**

Rust + Tauri 的跨平台桌面 NLE：时间线为 EDL 编辑清单，导出前不重编码。内置 MCP 服务器与 GUI 共享同一项目与引擎，Agent 的编辑以提案形式分阶段提交，附可播放的 diff 与可回退修订；Agent 可通过取帧工具真实看到画面。自带内嵌助手（用户自配 Anthropic API key），也可外接任意 MCP 客户端；功能覆盖多轨剪辑、转场/蒙版/关键帧、转录与按转录剪辑、节拍对齐、防抖、GPU 导出与平台合规检查。macOS/Linux 需系统 FFmpeg，Windows 版自带。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内嵌 MCP 服务器，Agent 与 GUI 操作同一项目、同一引擎
- Agent 编辑分阶段提案：diff 审查、试播、可回退修订与持久任务队列
- get_frame/skim_asset 等工具返回真实图像供模型查看
- 每个构建含转录（FFmpeg whisper 滤镜或进程内 whisper.cpp）

## 适用场景

- 让 Claude Code 等客户端通过 MCP 剪辑、粗剪我的素材
- 按转录文本删句并自动闭合时间线缺口
- 为 Reels/Shorts/TikTok 等平台检查成片规格并裁切画幅
- 对手持素材做防抖、配乐贴节拍、导出前混音响度规整

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L7: Kerf is a cross-platform desktop editor with an **embedded MCP server**, so an LLM
> L27: Plenty of tools bolt a chatbot onto a video editor. Kerf inverts that: the editor **is**
> L55: |**Multi-track NLE**|Bespoke timeline: video/audio/text tracks, free clip positioning with gaps, drag-to-move acros

## 星数曲线

```mermaid
xychart-beta
    title "OrellBuehler/kerf 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-12-07", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 13 --> 20
    line [15, 14, 15, 17, 18, 19, 19]
```

2026-11-23 15 → 2026-12-22 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `516b2c36c3e1` · [字段定义](../../DATASET.md)*
