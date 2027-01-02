# ViniCortez/VibeTextureDesigner

⭐ 30 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ViniCortez/VibeTextureDesigner) · 个人维护

**为 3D 模型一句话生成游戏可用 PBR 贴图的工具**

由资深贴图/材质艺术家开发的 PBR 贴图工具：读取一句简报（对象、材质、颜色、磨损）或一张照片，结合网格自身的几何信息（边缘、折痕、遮挡、朝天面）合成分层贴图，输出 basecolor/roughness/metallic/height/normal/ORM 等 4K 贴图与转台渲染。核心管线为 Blender 无头烘焙加 Python 合成，内置 48 个 CC0 表面扫描、22 种程序材质、19 个遮罩预设与 grunge。AI coding agent 通过 skills/ 目录的 SKILL.md 驱动整个流程，也可人工手写 recipe 图层；含 42 条规则的自动检查与对 Poly Haven 原件的量化对比工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一句话简报或照片生成 4K PBR 贴图全套贴图（basecolor/roughness/metallic/height/normal/ORM）
- skills/ 提供 SKILL.md 格式的 agent 技能供 AI coding agent 调用
- 42 条编号规则检查（vtd_check.py）与对原件的量化对比评分工具
- 库内置 48 个 CC0 扫描、22 种程序材质、19 组磨损/污渍遮罩预设

## 适用场景

- 为游戏资产快速生成带使用痕迹的 PBR 贴图
- 用 AI coding agent 按一句描述完成整套贴图流程
- 从单张照片复刻资产的材质与磨损分布
- 手工编写 recipe 图层做精细贴图控制

## 场景标签

`编码 Agent` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L21: VibeTextureDesigner lets an AI coding agent (or you) texture a 3D model from one sentence, from a photo, or against
> L171: `skills/` holds agent skills (`SKILL.md` files). `vtd-texturing` is the whole job in order, with all rules in one

## 星数曲线

```mermaid
xychart-beta
    title "ViniCortez/VibeTextureDesigner 星数(近 9 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 13 --> 31
    line [14, 21, 22, 24, 26, 27, 29, 30, 30]
```

2026-12-21 14 → 2027-01-02 30（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 low · 依据 README sha `055d84408734` · [字段定义](../../DATASET.md)*
