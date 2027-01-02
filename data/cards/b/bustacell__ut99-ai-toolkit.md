# bustacell/ut99-ai-toolkit

⭐ 5 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/bustacell/ut99-ai-toolkit) · [官网](https://bustacell.github.io) · 个人维护

**让 Claude Code 为 UT99 制作 frag 电影、渲染 Blender 场景并从代码生成地图的工具包**

面向 Unreal Tournament 99 玩家的工具集：由 AI 编码代理（Claude Code，兼容 Codex）驱动，读取用户自己的游戏安装，完成演示录像分析、脚本化摄像机拍摄与 OBS 录制剪辑、从游戏资产渲染 Blender 场景、以 Python 代码生成并自动测试地图、输出地图平面图与黑贴图诊断。要求 Windows、自有 UT99 副本（469 补丁）、OBS/FFmpeg/Python 等；安装会修改游戏目录与 INI 文件，README 建议使用独立副本并备份。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Demo Director：播放 .dem 录像、自动挑精彩瞬间、OBS 录制并卡点剪辑成 frag 电影
- Blender studio：从用户安装中提取地图、模型、动画并渲染脚本化场景
- Map generation：用 Python 代码写地图，经截图与 bot 试玩校验后构建
- Map atlas：读取现有地图生成俯视平面图并诊断黑贴图成因

## 适用场景

- 把我录的 UT99 演示录像自动剪成配乐 frag 电影
- 用游戏自带资产渲染 machinima 短片、预告或缩略图
- 不打开 UnrealEd，直接用代码生成并测试一张新地图
- 给所有地图批量生成带物品与 bot 路径的平面图

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L21: Tools, game-side code and documented recipes that let an AI coding agent work with **Unreal Tournament 99**: play a
> L23: designed to be driven by **Claude Code** (open the folder, describe what you want),

## 星数曲线

```mermaid
xychart-beta
    title "bustacell/ut99-ai-toolkit 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-28 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `43bbc76484ea` · [字段定义](../../DATASET.md)*
