# gracelungu/cosprite

⭐ 132 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/gracelungu/cosprite) · [官网](https://cosprites.openviewport.com) · 个人维护

**AI 协作像素画编辑器：Agent 画图，你来审阅修改**

本地运行的像素精灵编辑器与 Agent 工作台：Claude Code、Codex CLI、Gemini CLI 或 OpenCode 在项目文件夹里生成与动画化游戏美术，用户在浏览器编辑器（图层、帧、标签、洋葱皮、时间轴、场景合成、导出 PNG/精灵表/GIF）中查看、整理并做小幅修改，全部改动可通过 ⌘Z 撤销。支持 Godot/Unity/Unreal/GameMaker/Phaser 等引擎目录布局，定义了可 diff 的 *.sprite.json 格式与供 Agent 读取的指南，预览覆盖音频、地图、体素等多种资源。编辑器无需 Agent CLI 也可独立使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过用户自有账号运行 Agent CLI，不请求或存储 API key
- 图层/帧/洋葱皮/时间轴编辑器与 PNG、精灵表、GIF 导出
- 自定义 *.sprite.json 逐像素行字符串格式，便于 diff 与 Agent 写入
- 按 Godot/Unity/Unreal/GameMaker/Phaser 引擎规范归档资源

## 适用场景

- 让 AI 为游戏项目生成并动画化精灵图，自己再做精修
- 在既有 Godot/Unity 项目目录里直接管理 AI 产出的美术资源
- 查看并继续项目文件夹中已有的 Claude Code 会话

## 场景标签

`编码 Agent` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L3: **Cooperative sprite making with AI.** Claude Code (or Codex, Gemini CLI, or OpenCode) designs, draws and animates
> L29: |**An agent CLI** *(optional)*|Needed only for the AI features; the editor works without one. Install at least one 
> L109: **Ask Claude.** Open the chat (⌘J, or *Ask Claude*). Describe what you want: *"a 32×32 knight idle

## 星数曲线

```mermaid
xychart-beta
    title "gracelungu/cosprite 星数(近 14 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 15 --> 142
    line [25, 68, 78, 88, 100, 103, 104, 118, 123, 126, 127, 129, 132, 132]
```

2026-11-30 25 → 2026-12-16 132（+107）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `736a3f0bdfde` · [字段定义](../../DATASET.md)*
