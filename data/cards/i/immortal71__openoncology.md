# immortal71/openoncology

⭐ 74 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/immortal71/openoncology) · [官网](https://www.oncopurpose.com/) · 个人维护

**为测序实验室与肿瘤医生匹配肿瘤用药证据**

OpenOncology 读取肿瘤基因组检测结果（含 VCF），生成排序的候选药物清单及证据注释，供后续肿瘤医生对照诊断与治疗史解读。初始面向需要肿瘤解读支持的测序实验室，后续扩展至无分子肿瘤委员会的医院。项目自述为研究原型，结果须经肿瘤医生审核；证据数据库有独立访问与许可条款，临床部署需机构验证与监管评估。技术栈为 Next.js、FastAPI、Celery、PostgreSQL、MinIO 与 Nextflow，以 Docker Compose 部署。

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
- 接受包括 VCF 在内的基因组文件输入
- 基于 2,505 例 MSK CHORD 患者的回顾性基准数据
- Docker Compose 一键启动 Web 应用与 API

## 适用场景

- 测序实验室为送检样本生成候选药物与证据报告
- 无分子肿瘤委员会的医院获取用药证据注释
- 临床团队结合诊断与治疗史解读排序结果

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L13: OpenOncology assembles a ranked drug shortlist and evidence annotations from tumor genomic findings. The initial fo
> L41: The prototype accepts genomic files including VCF. A complete lab integration remains in development. The case walk

## 星数曲线

```mermaid
xychart-beta
    title "immortal71/openoncology 星数(近 13 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 35 --> 315
    line [292, 58, 185, 186, 185, 81, 80, 79, 77, 76, 75, 74, 74]
```

2026-11-02 292 → 2026-12-05 74（-218）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `168cef0b0278` · [字段定义](../../DATASET.md)*
