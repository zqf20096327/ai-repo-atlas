# FurinaWai77/miliastra-crazyworld-3d-modeling

⭐ 13 · Python · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/FurinaWai77/miliastra-crazyworld-3d-modeling) · [官网](https://github.com/FurinaWai77/miliastra-crazyworld-3d-modeling) · 个人维护

**给 AI 助手的《原神》千星奇域 3D 建模 Skill**

一个 Agent Skill 形式的建模规范与工具集：AI 助手读取 SKILL.md 后，用官方预制件或千星原生图元，按一句话描述搭建道具、建筑、场景或 2D 图案，内置防重复、布局层次、几何排查与多机位渲染检查规则。交付 .blend 工程、回读校验的 .gia 文件与离线 WebGL 预览页。基础图元路径只需 Python 3.10+ 标准库；Blender 与素材库（渊星/星构）仅在需要对应功能时安装。仓库不含游戏模型与账号数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预制件拼装、基础图元、像素画、几何拟合、折叠纸雕五种建模方式
- 交付 .blend/.request/.gia 与离线 WebGL 预览，.gia 交付前本机回读校验
- 内置重复使用、悬空穿模、构图层次的审查脚本与规则
- 免安装文本路径：只读 SKILL.md 即可得到搭建方案与图元 JSON

## 适用场景

- 为千星奇域 UGC 一句话生成可进游戏试用的场景文件
- 没有装 Blender 时先用文字拿到搭建方案和图元清单
- 按参考图还原图标、招牌、墙画等 2D 图案

## 场景标签

`AI 助手` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L11:  让能读取本地文件并运行命令的 AI 助手，结合《原神》千星奇域（Miliastra Wonderland）的 官方预制件和可上色图元 ，搭出布局合理、轮廓鲜明、细节耐看的 3D 场景或 2D 图案。
> L110: **通用方式**：在 GitHub 页面点击 **Code → Download ZIP** 并解压，或直接 `git clone`。在你使用的 AI 助手中打开该目录，先让它阅读 SKILL.md，再描述需求。适用于 Clau

## 星数曲线

```mermaid
xychart-beta
    title "FurinaWai77/miliastra-crazyworld-3d-modeling 星数(近 9 点)"
    x-axis ["2026-12-13", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 14
    line [3, 4, 6, 9, 12, 13, 12, 13, 13]
```

2026-12-13 3 → 2027-01-01 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `5c2946990e29` · [字段定义](../../DATASET.md)*
