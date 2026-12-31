# immortal71/openoncology

⭐ 198 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/immortal71/openoncology) · [官网](https://www.oncopurpose.com/) · 个人维护

**为测序实验室与肿瘤医生匹配肿瘤用药证据的开源工具**

输入肿瘤突变信息，列出可考虑的药物、每项药物的证据依据与缺失信息，输出须由肿瘤医生复核。面向需要肿瘤学解读支持的测序实验室，以及没有分子肿瘤委员会的医院。研究原型，尚无医院部署；基于 MSK CHORD 2,505 名患者的回顾性基准以预印本形式发布，且该评估使用独立的证据查询运行器，未评估完整应用流程。以 Docker Compose 栈本地运行，含 Web 界面与 API 文档。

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

- 输入基因组变异（含 VCF 文件），生成候选药物与证据标注及缺失信息清单
- 提供 2,505 例 MSK CHORD 患者的回顾性基准评估数据
- Web 界面与 API 文档并行提供（localhost:3000 与 :8000/docs）
- 工作流要求肿瘤医生复核报告

## 适用场景

- 测序实验室为肿瘤样本的突变结果寻找用药证据支持
- 无分子肿瘤委员会的医院辅助准备临床讨论材料
- 复现或检查回顾性药物排序基准实验

## 场景标签

 · 领域:生物信息学/精准肿瘤学

## 证据(README 行号)

> L9: OpenOncology takes a tumor's mutations and lists drugs to consider, with the evidence for each one and what is missi
> L45: |Patients with a prediction|2,466 / 2,505 (98.4%)|

## 星数曲线

```mermaid
xychart-beta
    title "immortal71/openoncology 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-04", "2026-12-12", "2026-12-25", "2026-12-31"]
    y-axis "stars" 62 --> 210
    line [76, 75, 74, 75, 198, 198]
```

2026-12-01 76 → 2026-12-31 198（+122）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5e625a4bf259` · [字段定义](../../DATASET.md)*
