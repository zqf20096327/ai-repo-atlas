# sou350121/Spatial-Intelligence-Handbook

⭐ 41 · Python · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/sou350121/Spatial-Intelligence-Handbook) · [官网](https://kensou.mintlify.app) · 个人维护 · 中文 README

**面向机器人/自驾工程师的跨本体空间智能中文手册**

以 GitHub 仓库形式维护的空间智能知识手册，将 SLAM、VIO、3D 重建、传感器选型与部署问题在机械臂、无人机、自动驾驶、人形、水下等本体间横向比较。内容按 foundations（共享底层：3DGS/VGGT/深度基础模型）、crossing（跨本体对照）、embodiments（应用层）等九个目录组织，含 153 篇 foundations 文章、133 个 dissection 文件与 3,665 条 Atlas JSONL 记录。由固定管线每日采集论文并以 DeepSeek 生成报告，正文仅发布核查通过的内容，不提供本地安装或运行步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨 embodiment 横向对照（crossing 目录，写入需跨 ≥3 个本体并附论文来源）
- Atlas 五轴组织 3,665 条论文记录，提供机器可读 atlas.jsonl
- foundations 收录 3DGS / VGGT / Depth Foundation / 经典 SLAM 共享底层
- 固定管线每日采集与评级论文，生成与核验沿用 DeepSeek

## 适用场景

- 跨本体转岗的算法工程师查找同类 SLAM/VIO 问题在不同平台的解法
- 研究者寻找跨 embodiment 失败模式对比中的论文方向
- 传感器/硬件团队查阅 SWaP-C 工程选型材料
- 按 benchmarks 目录了解 ScanNet++/EuRoC/nuScenes 等基准的条件与失败模式

## 场景标签

`教程课程` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: **A cross-embodiment spatial-AI handbook.**
> L96: 把各 embodiment 的同类问题按适用条件横向对比。写入门槛极高:必须跨 ≥3 embodiment、每 embodiment 附论文来源、至少 1 个工程数字、文末必须有 Boundary 段。
> L31: > 统计快照：2026-10-20。`foundations/` 为 153 篇（排除 README、overview 与 github_failure_atlas）；全仓有 133 个 `*_dissection.md` 文件。

## 星数曲线

```mermaid
xychart-beta
    title "sou350121/Spatial-Intelligence-Handbook 星数(近 6 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-20", "2026-11-22", "2026-12-04", "2026-12-09"]
    y-axis "stars" 36 --> 42
    line [37, 38, 39, 40, 41, 41]
```

2026-11-10 37 → 2026-12-09 41（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `5b76b72a4953` · [字段定义](../../DATASET.md)*
