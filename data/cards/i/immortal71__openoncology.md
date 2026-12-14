# immortal71/openoncology

⭐ 75 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/immortal71/openoncology) · [官网](https://www.oncopurpose.com/) · 个人维护

**为测序实验室与肿瘤医生匹配肿瘤基因变异的证据与药物排序**

OpenOncology 从肿瘤基因组检测结果（支持 VCF 等文件）生成排序的候选药物清单及证据注释，面向需要肿瘤学解读支持的测序实验室以及没有分子肿瘤委员会的医院。工作流分三步：提供基因组发现与癌症背景、查看候选药物与证据注释及缺失信息、由肿瘤医生结合诊断与治疗史解读报告。定位为研究原型，结果须肿瘤医生复核；基于 Next.js/FastAPI/Celery/PostgreSQL/MinIO/Nextflow 技术栈，用 Docker Compose 本地运行。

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
- 在 2,505 例 MSK CHORD 患者回溯性基准上保存了评估实验
- 提供 Web 界面与 API 参考文档

## 适用场景

- 测序实验室为肿瘤样本生成候选药物排序报告
- 无分子肿瘤委员会的医院获取证据注释辅助解读
- 研究人员复现回溯性药物排序基准实验

## 场景标签

 · 领域:生物医学/精准肿瘤学

## 证据(README 行号)

> L13: OpenOncology assembles a ranked drug shortlist and evidence annotations from tumor genomic findings. The initial fo
> L15: The repository is a research prototype. Results require oncologist review. The current product scope explains what 
> L49: |Patients with a prediction|2,466 / 2,505 (98.4%)|

## 星数曲线

```mermaid
xychart-beta
    title "immortal71/openoncology 星数(近 12 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-12", "2026-12-14"]
    y-axis "stars" 63 --> 197
    line [185, 186, 185, 81, 80, 79, 77, 76, 75, 74, 75, 75]
```

2026-11-15 185 → 2026-12-14 75（-110）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `fec3ef176b54` · [字段定义](../../DATASET.md)*
