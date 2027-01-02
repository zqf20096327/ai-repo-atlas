# onuncapca1973/patchmind-free-api-for-blender

⭐ 720 · GPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/onuncapca1973/patchmind-free-api-for-blender) · 组织维护

**Blender 插件：AI 只编辑选中区域的贴图与细节**

面向 Blender 4.2+ 的 Windows x64 插件，通过选区（视口矩形/套索/笔刷、编辑模式面选择、物体级）限定生成范围：仅上传选中区域的图像、深度与法线和提示词，其余场景留在本地。支持重贴图、材质替换、浮雕细节、部件替换与清理，结果以可隐藏、可调透明度的编辑层保存，不覆盖原始材质与网格，可烘焙导出。AI 运行在免费托管服务上，无需 API key 与账号，采用公平使用队列。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种选区模式（Region/Part/Object）限定生成范围，未选区域锁定
- 重贴图/材质替换/浮雕细节/部件替换/清理五种动作
- 非破坏性编辑层：可隐藏、排序、调透明度，支持撤销与烘焙
- 免费托管 AI 服务，无需 API key、账号或付费计划

## 适用场景

- 给墙面局部添加苔藓、污渍与裂纹等磨损细节
- 为角色或道具的局部快速生成疤痕、缝线、铆钉等表面细节
- 同一模型批量产出不同材质与配色的展示变体
- 为游戏资产生成不同关卡或阵营的贴图变体

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5:  Free AI for Blender that edits only what you select.
> L36: The release bundle targets Windows x64 with Blender 4.2 or later. Keep an internet connection while generating: the

## 星数曲线

```mermaid
xychart-beta
    title "onuncapca1973/patchmind-free-api-for-blender 星数(近 9 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-22", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 290 --> 760
    line [329, 714, 715, 716, 717, 718, 721, 720, 720]
```

2026-12-09 329 → 2027-01-02 720（+391）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `8ce6b2bb3ff8` · [字段定义](../../DATASET.md)*
