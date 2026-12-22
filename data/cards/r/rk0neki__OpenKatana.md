# rk0neki/OpenKatana

⭐ 110 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/rk0neki/OpenKatana) · 个人维护

**AI agent 驱动的代码化视频剪辑引擎：素材进成片出**

OpenKatana 是一个开源剪辑引擎，用户的 AI agent 通过 83 个 CLI/MCP 工具操作时间线、排版、转场、相机、音频、3D 与特效，把照片、素材和音乐组装为成片，结果保留为可编辑项目而非扁平视频。提供 ComfyUI Apps、Studio、CLI 与 MCP 四个入口，共用同一项目文件并带版本检查。时间线为 JSON，帧在 headless Chrome 中绘制，FFmpeg 编码。需 Python 3.11+ 与 Git，FFmpeg 与浏览器另行安装；模型可选、单独安装。受 Higgsfield Katana 启发，基于 Comfy 开发者平台构建。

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

- 83 个工具供 AI agent 驱动剪辑，项目保持可编辑状态
- ComfyUI Apps/Studio/CLI/MCP 四入口共用同一项目文件
- 37 个代码定义的合成特效包，全部支持关键帧
- 本地运行无账号，Apache-2.0，模型可选且单独安装

## 适用场景

- 让 agent 把照片文件夹剪成带节奏的故事片
- 把实拍素材按音乐自动卡点剪辑
- 用代码创作 3D 动画产品片与动态图形

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: OpenKatana is an independent, open-source **editing engine your AI agent drives: your photos, footage and music in, 
> L35: - **Your agent edits, with real tools.** Instead of one prompt-to-video model, your own AI agent cuts real footage
> L167: OpenKatana offers **75 CLI/MCP tools** (see them all). Your agent supplies the creative

## 星数曲线

```mermaid
xychart-beta
    title "rk0neki/OpenKatana 星数(近 18 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 82 --> 112
    line [84, 85, 89, 90, 93, 94, 96, 95, 97, 98, 100, 103, 104, 105, 106, 108, 110, 110]
```

2026-11-23 84 → 2026-12-22 110（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `40580d4b50b6` · [字段定义](../../DATASET.md)*
