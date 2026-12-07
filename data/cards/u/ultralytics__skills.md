# ultralytics/skills

⭐ 47 · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/ultralytics/skills) · [官网](https://www.ultralytics.com) · 组织维护

**教 AI 编码代理使用 Ultralytics YOLO 全流程的技能集**

为 Ultralytics Platform、ultralytics Python 包和 yolo CLI 编写的 Agent Skills 集合：以 8 个 SKILL.md 形式向 Claude Code、Codex、Cursor 等读取 Agent Skills 格式的编码代理传授计算机视觉全生命周期知识，覆盖数据/标注、训练、调参、推理/跟踪、导出/部署，并含权重名、参数表等版本易变目录的伴随文件。插件仅含指令文本，加载时不执行任何代码；事实基于 ultralytics v8.4.218 与现行 Platform 文档，运行时以已装版本输出为准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个按生命周期阶段划分的技能：模型选择、数据集、训练、调参、推理、导出、Platform CLI
- 覆盖 YOLO26/11/v8、YOLO-World、YOLOE、SAM、RT-DETR 等模型系列与 ONNX/TensorRT/CoreML/OpenVINO 等导出格式
- 支持 Claude Code、Codex 插件市场安装，其他代理可复制 skills 目录使用
- 插件仅含指令，加载时不运行任何代码

## 适用场景

- 在 Claude Code/Codex 里用自然语言驱动 YOLO 训练与导出流程
- 查询准确的模型权重名称与 CLI/Python 语法
- 通过 Platform CLI 脚本化管理数据集、云端训练与部署

## 场景标签

`目标检测` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: # 🧠 Ultralytics Agent Skills
> L7: Agent skills for Ultralytics Platform, the `ultralytics` Python package, and the `yolo` CLI. They teach AI coding ag
> L26: Each skill is a `SKILL.md` of procedures, decision tables, and gotchas, with Codex and ChatGPT presentation metadat

## 星数曲线

```mermaid
xychart-beta
    title "ultralytics/skills 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-16", "2026-11-21", "2026-11-25", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 31 --> 48
    line [32, 38, 40, 41, 42, 46, 47, 47]
```

2026-11-07 32 → 2026-12-07 47（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `d52564352a8e` · [字段定义](../../DATASET.md)*
