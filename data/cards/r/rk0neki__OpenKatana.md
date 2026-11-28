# rk0neki/OpenKatana

⭐ 90 · Python · Apache-2.0 · 推送 2026-11-04 · [GitHub](https://github.com/rk0neki/OpenKatana) · 个人维护

**让 AI agent 用代码驱动视频剪辑的开源剪辑引擎**

OpenKatana 是一个开源视频剪辑引擎：输入照片、素材与音乐，由用户的 AI agent 调用其 75 个 CLI/MCP 工具生成时间线并完成剪辑，输出保持可编辑项目而非成品片段。提供 ComfyUI Apps、Studio、CLI 与 MCP 四种入口，共享同一项目文件并带版本检查。引擎在无头 Chrome 中逐帧渲染效果，FFmpeg 编码。需要 Python 3.11+ 与 Git，FFmpeg 与受支持浏览器另行安装；生成模型可选、单独安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 75 个 CLI/MCP 工具，agent 写时间线、引擎本地渲染
- ComfyUI Apps/Studio/CLI/MCP 四入口共享同一项目与修订检查
- 37 个代码化合成效果（扭曲/光效/时间/模糊/风格化/生成器）
- analyze_reference 按 60fps 分析参考剪辑并转为时间线设置

## 适用场景

- 把照片文件夹做成有节奏的故事短片
- 让 agent 按参考视频的节奏剪辑自己的素材配乐
- 用代码创作 3D 场景产品片与动态文字图形

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: OpenKatana is an independent, open-source **editing engine your AI agent drives: your photos, footage and music in, 
> L144: OpenKatana offers **75 CLI/MCP tools** (see them all). Your agent supplies the creative
> L218: **Can I use it in ComfyUI without an agent?** Yes, through the Apps.

## 星数曲线

```mermaid
xychart-beta
    title "rk0neki/OpenKatana 星数(近 24 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28"]
    y-axis "stars" 0 --> 98
    line [7, 9, 10, 11, 16, 19, 21, 5, 63, 67, 69, 72, 76, 77, 78, 80, 81, 82, 83, 84, 85, 89, 90, 90]
```

2026-10-26 7 → 2026-11-28 90（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `3843bf70a1f4` · [字段定义](../../DATASET.md)*
