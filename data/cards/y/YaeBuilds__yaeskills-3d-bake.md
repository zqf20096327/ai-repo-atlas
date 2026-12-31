# YaeBuilds/yaeskills-3d-bake

⭐ 3 · Python · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/YaeBuilds/yaeskills-3d-bake) · [官网](https://youtube.com/@yaebuilds) · 个人维护

**为 Roblox Studio 自动生成合规 PBR 3D 资产的管线**

Python+Blender 命令行管线：从 Poly Haven/Sketchfab 抓取 CC0/CC-BY 模型或读取本地 GLB/GLTF/OBJ/FBX 文件，在无头 Blender 中减面至目标三角数并烘焙保持金属反射的 PBR，输出 Roblox 可导入的 .glb，附视觉 QA 预览图与自动生成的 Credits.luau 署名脚本；支持 Roblox Open Cloud 批量上传。仅处理静态道具，不支持绑定骨骼的角色与动画，透明材质烘焙为实体。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令完成抓取、减面、PBR 烘焙与 Credits.luau 生成
- 适配 Roblox 10,000 三角形上限，金属反射保留
- Sketchfab 仅拉取商用安全的 CC0/CC-BY 模型
- 提供 SKILL.md 供 AI 编码代理调用

## 适用场景

- 批量把本地 GLB/OBJ 模型转成 Roblox 可用的 PBR 资产
- 从 Poly Haven/Sketchfab 抓取可商用的免费模型做游戏道具
- 为 CC-BY 素材自动生成署名脚本

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L9: Download free 3D models (or use your own folder) and automatically turn them into **Roblox-ready PBR `.glb` assets**
> L15: Works with **Antigravity, Claude Code, Codex, Cursor, Windsurf**, or any AI coding agent. Just paste this:
> L25: You only need **Python 3.10+** and **Blender 4.x or 5.x** (free at blender.org).

## 星数曲线

```mermaid
xychart-beta
    title "YaeBuilds/yaeskills-3d-bake 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `9f1daffc5229` · [字段定义](../../DATASET.md)*
