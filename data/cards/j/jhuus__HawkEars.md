# jhuus/HawkEars

⭐ 18 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/jhuus/HawkEars) · 组织维护

**音频录音中的鸟类等动物声音识别与复核工具**

HawkEars 在音频录音中检测动物声音并辅助复核结果：加拿大/北美北部目录覆盖鸟类、两栖类和哺乳类共 431 个目标，全球范围使用 11,560 个 BirdNET 类别。提供 GUI（项目管理、频谱图复核、音频回放、导出报告）、CLI（批处理/脚本化）和 Python API 三种接口，支持多模型组合与集成加权分析，模型检查点随仓库发布并通过 init 命令下载校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GUI 项目化工作流：选录音、跑分析、带频谱图与音频回放复核检测
- 三接口：GUI、CLI 批处理与 Python API 集成
- 支持 HawkEars、BirdCODE、BirdNET 多模型组合与集成分析
- 可生成 BriteKit 兼容的蒸馏教师目标数据

## 适用场景

- 对野外被动声学监测录音批量识别鸟种
- 复核并修正声学检测的物种标注与时间边界
- 导出音频标签用于训练声学分类模型

## 场景标签

 · 领域:生态学/生物声学

## 证据(README 行号)

> L3: ## Introduction
> L8: HawkEars provides three interfaces:
> L12: - Application programming interface (API) for integrating analysis into Python programs.

## 星数曲线

```mermaid
xychart-beta
    title "jhuus/HawkEars 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-03 18 → 2027-01-02 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8976eef83963` · [字段定义](../../DATASET.md)*
