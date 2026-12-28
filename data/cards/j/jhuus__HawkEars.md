# jhuus/HawkEars

⭐ 18 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/jhuus/HawkEars) · 组织维护

**从音频录音中检测并识别鸟类等动物声音的分析工具**

HawkEars 对音频录音做动物声音检测与物种识别，加拿大/北美北部目录覆盖 431 个目标（鸟类、两栖类、哺乳类），全球模式使用 11,560 个 BirdNET 类别。提供 GUI（项目管理、查看频谱图并回放审核检出）、CLI（批量分析与脚本化流程）和 Python API 三种接口，支持修正识别结果与边界、导出报告或音频标签，项目保留设置与审核历史。仓库含源码与训练好的模型，但不包含训练原始数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种接口：GUI、CLI 与 Python API
- 区域目录 431 目标 / 全球 BirdNET 11,560 类别
- 支持 BirdCODE 与 BirdNET 模型及多模型集成模式
- 可生成 BriteKit 兼容的蒸馏教师目标

## 适用场景

- 批量分析野外录音并审阅物种检出结果
- 修正识别与检测边界后导出音频标签数据
- 生态学研究中的声学监测与论文引用分析

## 场景标签

`目标检测` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L4: HawkEars detects animal sounds in audio recordings and helps you review the results. The Canada / Northern USA catal
> L11: - Command-line interface (CLI) for batch analysis and scripted workflows.

## 星数曲线

```mermaid
xychart-beta
    title "jhuus/HawkEars 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-29 18 → 2026-12-28 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e1133d3b4f86` · [字段定义](../../DATASET.md)*
