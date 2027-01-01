# google-deepmind/origami-design

⭐ 33 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/google-deepmind/origami-design) · 组织维护

**面向折纸设计者的盒式褶皱折痕图案生成库与 CLI**

DeepMind 发布的 Python 库与 CLI（bp_pipeline），将度量 3D 树状骨架（StickFigure）转换为全局可平折的盒式褶皱折痕图案与 3D 成形模型，流程覆盖骨架校验、整数网格装箱搜索、折痕求解、全局平折性验证与 3D 塑形。附带浏览器 Studio 与基于 Pyodide 的本地编辑器、47 个内置示例，以及打包在 .agents/ 下的六个 agent 技能。需 Python 3.14+，从源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 骨架到折痕图案到 3D 成形的完整流水线与 bp.fold 一键调用
- 全局平折性验证（移植自 Flat-Folder）与 2,676 树基准评测
- 浏览器 Studio 导出 720p–4K 60fps 折叠视频，编辑器本地运行零上传
- 捆绑六个 AI agent 技能与端到端设计 agent 定义

## 适用场景

- 把 3D 骨架设计转成可平折的盒式褶皱折痕图案
- 在浏览器中折叠、展开并导出折纸动画与展示视频
- 折纸计算研究的基准评测与可复现实验
- 为编码 agent 配置折纸设计技能

## 场景标签

 · 领域:计算折纸/科研工具

## 证据(README 行号)

> L79: `bp_pipeline` (`bp`) is a standalone Python library and CLI accompanying the
> L117:  (`bp.build_folded_mesh_3d()`), and portable AI agent skills under
> L205: Six portable AI agent skills and an end-to-end designer agent definition are

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/origami-design 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 10 --> 35
    line [12, 13, 14, 24, 25, 26, 27, 28, 29, 30, 33, 33]
```

2026-12-02 12 → 2027-01-01 33（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `dfb708ccd462` · [字段定义](../../DATASET.md)*
