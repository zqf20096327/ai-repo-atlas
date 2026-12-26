# ViniCortez/VibeTextureDesigner

⭐ 26 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ViniCortez/VibeTextureDesigner) · 个人维护

**给 AI 编码代理用的 3D PBR 纹理生成 CLI 工具**

由一位有十余年游戏纹理经验的艺术师开发的 PBR 纹理工具：从一句话简报、一张照片或已有贴图出发，经 Blender 烘焙网格映射（位置/曲率/遮挡等）、简报转配方、图层合成，输出 4K basecolor/roughness/metallic/normal/ORM 贴图，全程 headless。核心机制是把纹理师经验写成 skills/ 下可被 AI 代理读取的规则文件，并用 38 项检查与对比打分工具验证结果；也可脱离 AI 手写配方。依赖 Python 3.11+ 与 Blender 4.2+，Rust 仅用于图像小工具，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- skills/ 目录提供 SKILL.md 格式的纹理规则供 AI 代理执行
- 简报→配方→合成→渲染对比的 headless 全流程，输出 4K PBR 贴图
- 48 个 CC0 表面扫描 + 17 种程序化材质 + 19 个磨损/污渍遮罩预设
- vtd_look.py / vtd_check.py 等工具对结果做量化对比与规则检查

## 适用场景

- 让 Claude Code 等编码代理为游戏资产生成做旧 PBR 纹理
- 从单张照片为道具生成成套贴图
- 手写配方精确控制大型资产的材质分区与贴花

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L21: VibeTextureDesigner lets an AI coding agent (or you) texture a 3D model from one sentence, from a photo, or against
> L171: `skills/` holds agent skills (`SKILL.md` files). `vtd-texturing` is the whole job in order, with all rules in one

## 星数曲线

```mermaid
xychart-beta
    title "ViniCortez/VibeTextureDesigner 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 13 --> 27
    line [14, 21, 22, 24, 26]
```

2026-12-21 14 → 2026-12-26 26（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 low · 依据 README sha `2123b011e056` · [字段定义](../../DATASET.md)*
