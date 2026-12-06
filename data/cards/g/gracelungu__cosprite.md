# gracelungu/cosprite

⭐ 103 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/gracelungu/cosprite) · [官网](https://cosprites.openviewport.com) · 个人维护

**与 Claude Code 等 agent 协作制作像素精灵的编辑器**

本地运行的像素美术编辑器：Claude Code、Codex CLI 或 Gemini CLI 在项目文件夹中设计、绘制并动画化游戏素材，cosprite 提供查看、组织、审查与精细修改的界面，agent 的改动实时显示且支持撤销。内置图层、帧、洋葱皮、时间轴、调色板与 PNG/精灵表/GIF 导出，支持 Godot、Unity、Unreal、GameMaker、Phaser 等引擎的素材目录结构；编辑器功能不依赖 agent CLI，AI 功能需另行安装并登录至少一个 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过用户已登录的 CLI 运行 agent，不请求或存储 API key
- 支持 Godot/Unity/Unreal/GameMaker/Phaser 引擎素材布局
- 内置 sprite.json/scene.json 文件格式与 helper CLI，供 agent 读写
- 聊天模式与终端模式两种驱动 agent 的方式，含 skills 与 MCP connectors 管理

## 适用场景

- 让 agent 按描述生成精灵动画再手动精修
- 为 Godot/Unity 项目按引擎目录规范整理游戏素材
- 在编辑器中浏览与预览游戏资产（音效、地图、字体、体素模型等）

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Cooperative sprite making with AI.** Claude Code (or Codex, or Gemini CLI) designs, draws and animates
> L29: |**An agent CLI** *(optional)*|Needed only for the AI features; the editor works without one. Install at least one 
> L36: cosprite runs these CLIs with your own sign-in; it never asks for or stores API keys.

## 星数曲线

```mermaid
xychart-beta
    title "gracelungu/cosprite 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 18 --> 110
    line [25, 68, 78, 88, 100, 103]
```

2026-11-30 25 → 2026-12-06 103（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `05b62b3a3308` · [字段定义](../../DATASET.md)*
