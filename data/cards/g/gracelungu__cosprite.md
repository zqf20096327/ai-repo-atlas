# gracelungu/cosprite

⭐ 140 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/gracelungu/cosprite) · [官网](https://cosprites.openviewport.com) · 个人维护

**与 Claude Code 等 agent CLI 协作制作游戏像素美术的编辑器**

一个本地运行的像素精灵编辑器：agent CLI（Claude Code、Codex、Gemini CLI、OpenCode）在项目文件夹里设计、绘制和动画游戏素材，cosprite 提供实时查看、组织、审阅与精细修改的界面，所有改动可通过 ⌘Z 撤销。支持 Godot/Unity/Unreal 等引擎的资产目录布局，内置图层、帧、时间轴、洋葱皮、场景合成器与 PNG/精灵表/GIF 导出；聊天内可通过图像/视频 API 生成精灵表与逐帧动画。编辑功能不依赖 agent CLI，可单独使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行用户已有的 agent CLI，使用其自有账号登录，不存储 API key
- 像素编辑器：图层、帧、标签、洋葱皮、时间轴、场景合成、多格式导出
- 聊天内图像/视频生成精灵表、动画、三视图与帧编辑（fal/OpenAI/Gemini/Replicate）
- 自定义 JSON 文件格式便于 diff 与 agent 读写，随附 helper CLI

## 适用场景

- 在游戏项目中让 AI agent 绘制并动画精灵，同时在编辑器里审阅修改
- 按 Godot/Unity 等引擎目录规范组织游戏资产
- 从图像或视频素材中提取帧生成像素精灵

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: **Cooperative sprite making with AI.** Claude Code (or Codex, Gemini CLI, or OpenCode) designs, draws and animates
> L4: your game art in your project folder; cosprite is where you see it, organise it, review it and
> L29: |**An agent CLI** *(optional)*|Needed only for the AI features; the editor works without one. Install at least one 

## 星数曲线

```mermaid
xychart-beta
    title "gracelungu/cosprite 星数(近 21 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 14 --> 151
    line [25, 68, 78, 88, 100, 103, 104, 118, 123, 126, 127, 129, 132, 133, 134, 135, 136, 138, 139, 140, 140]
```

2026-12-01 25 → 2026-12-30 140（+115）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f9614a9c1531` · [字段定义](../../DATASET.md)*
