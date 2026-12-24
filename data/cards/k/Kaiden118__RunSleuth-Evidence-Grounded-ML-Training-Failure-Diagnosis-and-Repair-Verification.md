# Kaiden118/RunSleuth-Evidence-Grounded-ML-Training-Failure-Diagnosis-and-Repair-Verification

⭐ 29 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/Kaiden118/RunSleuth-Evidence-Grounded-ML-Training-Failure-Diagnosis-and-Repair-Verification) · 个人维护

**对 LLM agent 的 ML 训练声明做证据核验与修复验证的基准工具**

RunSleuth 提供两个研究任务：其一审计 agent 构建的医学图像分类器声明，通过预先封存的图像来源/医院数据（HAM10000 四来源、Camelyon17-WILDS 五医院）检验声明是否成立；其二验证 agent 对训练代码故障的修复，用隐藏行为测试标注 180 个修复候选，并以度量门控、失败签名与探针运行组成 RunSleuth v2 验证器给出 accept/review/reject 判定。面向 ML 可靠性研究者，提供 CLI 命令与 Docker 镜像，当前结果待盲审标签确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 九个封存数据划分（pre-registered regimes）对 agent 声明逐条评分
- RunSleuth v2 通过运行记录加按证据缺口选择的探针运行验证修复
- 覆盖九类训练故障签名（冻结头、学习率过高、缺少 optimizer.step 等）
- 三张证据表：来源溯源、重随机种子复现、划分匹配留出

## 适用场景

- 评估 AI agent 构建的医学影像分类器在未见数据上的声明可信度
- 批量验证 agent 产出的训练代码修复是否真正有效
- 诊断训练运行中的静默故障

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: RunSleuth checks what LLM agents claim about the training code and the models they
> L107: |Metric gate|Validation accuracy against the healthy run on the same seed; thresholds calibrated on correct runs|a
> L111: |RunSleuth v2|Run records, then probe runs chosen by the evidence gap; a control runs the same probes in a fixed o

## 星数曲线

```mermaid
xychart-beta
    title "Kaiden118/RunSleuth-Evidence-Grounded-ML-Training-Failure-Diagnosis-and-Repair-Verification 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-04", "2026-12-24"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-11-25 28 → 2026-12-24 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1b9afbd94804` · [字段定义](../../DATASET.md)*
