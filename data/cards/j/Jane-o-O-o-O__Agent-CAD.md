# Jane-o-O-o-O/Agent-CAD

⭐ 19 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/Jane-o-O-o-O/Agent-CAD) · 个人维护 · 中文 README

**把自然语言与设计文档转为参数化 3D 模型与 2D 工程图的 CAD agent**

开源 AI CAD 应用：将机械设计需求转为参数化 B-Rep 实体与可编辑 2D 图纸，几何内核基于 build123d 0.11.1/OpenCascade，每次发布生成 STEP/STL/GLB/DXF/SVG/CAD IR/Python 七类同版本工件并提供 BOM。支持对话式参数编辑、几何校验与不可变修订历史；明确提示词可离线解析无需模型 key，更宽泛的自然语言需配置 OpenAI 兼容端点。默认 strict worker 仅支持 Linux（Landlock ABI≥3），中文界面名 CAD大王。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言/离线中文提示词生成参数化 CAD IR 与实体几何
- 每次修订发布 STEP/STL/GLB/DF/SVG/IR/Python 七类工件与 BOM
- 几何校验（拓扑、尺寸、体积、STEP 回读）与不可变修订历史
- 对话式原子补丁编辑，拒绝的编辑保留最后有效修订

## 适用场景

- 输入中文尺寸描述直接生成安装板、轴套等机械零件
- 对话式改参数并回滚到历史有效版本
- 导出 DXF/SVG 工程图供 CAD 软件交换使用
- 从装配体定义生成 BOM 清单

## 场景标签

 · 领域:工业设计/CAD

## 证据(README 行号)

> L14: Agent-CAD is an open-source AI CAD application that turns mechanical design requirements into parametric 3D solids 
> L100: The workbench publishes a new revision after rebuilding and validation. Previous STEP files remain available in hi
> L111: The default `strict` CAD worker requires **Linux with Landlock ABI >= 3 and libseccomp2**. Unsupported hosts rejec

## 星数曲线

```mermaid
xychart-beta
    title "Jane-o-O-o-O/Agent-CAD 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-18", "2026-12-24", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 13 --> 20
    line [14, 15, 16, 17, 18, 19, 19]
```

2026-12-03 14 → 2027-01-02 19（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8e5c5d6a9cbf` · [字段定义](../../DATASET.md)*
