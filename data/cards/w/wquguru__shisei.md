# wquguru/shisei

⭐ 638 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/wquguru/shisei) · [官网](https://shisei.indaloop.app) · 个人维护

**CC0 人体模型姿势参考图库，供 AI 绘图工具作姿势参考**

自制的 CC0 无面人体模型姿势参考图库：4 个系列共 280 个姿势，每个姿势提供正面、四分之三、侧面、俯视、仰视 5 个机位的线稿，多数视角另有黏土、深度与法线贴图（对齐线稿，可用于 ControlNet）。每张图经人工 QC，被剔除的视图保留原因记录。目录数据以 JSON/CSV 提供，四语命名；仓库含零依赖静态画廊，用 Python 脚本构建与校验。提示性内容默认模糊处理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 280 姿势 × 5 机位的线稿，含黏土/深度/法线贴图共 944 视角
- 深度与法线贴图与线稿像素对齐，供 ControlNet 使用
- 每视图经 QC 审查，data/qc.json 记录剔除原因
- 目录 catalog.json/csv 提供日/中/英/韩四语名称

## 适用场景

- 给图像生成工具上传姿势参考，保持人物姿态跨图一致
- ControlNet 中以深度/法线图控制构图
- 绘画时查找特定姿势的多角度人体参考

## 场景标签

 · 领域:AI 绘画素材/艺术参考

## 证据(README 行号)

> L5: **A free (CC0) mannequin pose reference library: 280 poses in four series × 5 camera angles, drawn as clean line art
> L6: most views also as clay, depth and normal maps, for Nano Banana, ChatGPT, ComfyUI, Midjourney and other AI image too
> L54: - **Clay, depth and normal maps** for 944 of the line views (270 sets), made from the line art and pixel-aligned wi

## 星数曲线

```mermaid
xychart-beta
    title "wquguru/shisei 星数(近 23 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 545 --> 646
    line [553, 560, 566, 573, 577, 584, 587, 591, 592, 594, 603, 605, 607, 608, 618, 622, 623, 626, 627, 630, 635, 638, 638]
```

2026-11-20 553 → 2026-12-19 638（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `95d02e0a6cbf` · [字段定义](../../DATASET.md)*
