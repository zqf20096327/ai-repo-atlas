# immortal71/openoncology

⭐ 198 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/immortal71/openoncology) · [官网](https://www.oncopurpose.com/) · 个人维护

**为测序实验室从肿瘤基因变异匹配排序药物证据**

开源的肿瘤药物证据匹配工具：输入肿瘤基因组检测结果（含 VCF），生成排序的候选药物清单与证据注释，并标注缺失信息，供肿瘤医生结合诊断与治疗史复核。定位为研究原型，结果须经肿瘤医生审查。基于 2,505 例 MSK CHORD 患者的回溯基准给出评估指标。技术栈为 Next.js、FastAPI、Celery、PostgreSQL、MinIO 与 Nextflow，通过 Docker Compose 本地运行，提供 Web 界面与 API 文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从肿瘤基因组发现生成排序药物清单与证据注释
- 接受 VCF 等基因组文件输入
- 内置 2,505 例 MSK CHORD 患者的回溯基准实验
- 提供 Web 应用与 API 文档

## 适用场景

- 测序实验室为肿瘤报告获取药物解读支持
- 无分子肿瘤委员会的医院参考证据排序结果
- 研究人员复现回溯基准评估

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: OpenOncology assembles a ranked drug shortlist and evidence annotations from tumor genomic findings. The initial foc
> L45: |Patients with a prediction|2,466 / 2,505 (98.4%)|
> L79: The stack uses Next.js, FastAPI, Celery, PostgreSQL, MinIO and Nextflow. Start with the architecture guide or contr

## 星数曲线

```mermaid
xychart-beta
    title "immortal71/openoncology 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-12", "2026-12-25", "2026-12-26"]
    y-axis "stars" 62 --> 210
    line [79, 77, 76, 75, 74, 75, 198, 198]
```

2026-11-27 79 → 2026-12-26 198（+119）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0334c92f43e3` · [字段定义](../../DATASET.md)*
