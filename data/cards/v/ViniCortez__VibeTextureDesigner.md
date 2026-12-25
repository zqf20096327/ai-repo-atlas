# ViniCortez/VibeTextureDesigner

⭐ 24 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ViniCortez/VibeTextureDesigner) · 个人维护

**面向 3D 美术与 AI agent 的 PBR 纹理生成 CLI 工具**

由有十余年游戏资产纹理经验的艺术作者维护的 Rust CLI + Python 合成管线：从网格烘焙（法线/曲率/AO/材质 ID）出发，用户或 AI coding agent 编写 JSON recipe 描述对象的故事与材质层，工具在 Blender headless 下逐层合成 basecolor、roughness、metallic、height、normal、ORM 等 4K 贴图，并产出转台预览。内置 48 个 CC0 扫描材质、12 个程序化材质、掩码预设与 grunge 库，附 tiling/map_stats/vtd_compare 质检工具与 SKILL.md agent 技能。需 Rust 1.85+、Python 3.11+、Blender 4.2+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JSON recipe 驱动的分层 PBR 纹理合成，输出 4K 贴图与转台预览
- 掩码源自网格本身（边缘、凹陷、朝上表面、手触位置）
- 内置 48 个 CC0 扫描材质与掩码/grunge 预设库，首次使用时下载缓存
- 提供 SKILL.md agent 技能，供 Claude Code 类 AI agent 调用整条管线

## 适用场景

- 为游戏资产生成带磨损、污渍、锈迹叙事的 PBR 贴图
- 让 AI coding agent 依据技能文件自动完成 3D 模型的纹理制作
- 依据照片或文字简介重建参考资产的纹理并逐区域比对打分

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L18: VibeTextureDesigner lets an AI coding agent (or you) texture a 3D model by writing a short
> L141: `skills/` holds agent skills (`SKILL.md` files). `vtd-texturing` teaches
> L128: Requirements: Rust 1.85+, Python 3.11+, Blender 4.2+ (baking and previews), and

## 星数曲线

```mermaid
xychart-beta
    title "ViniCortez/VibeTextureDesigner 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 13 --> 25
    line [14, 21, 22, 24, 24]
```

2026-12-21 14 → 2026-12-25 24（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d92446786b16` · [字段定义](../../DATASET.md)*
