# material-hub/promat

⭐ 6 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/material-hub/promat) · [官网](https://huggingface.co/spaces/Habibur1003266/PROMAT) · 组织维护

**为材料研究者生成晶体结构的微调 Gemma 语言模型**

PROMAT 是在 110,728 条 Materials Project 晶体上用 LoRA 微调的 Gemma 4 12B 语言模型：输入化学式与空间群，输出晶格参数、元素与分数坐标文本。仓库提供代码、8 个 notebook、LoRA 适配器、合并脚本与 SrZrS3 太阳能吸收体筛选的全部数据（21,568 条回答、354 个新结构）。生成与 LoRA 微调需 40 GB GPU；测试可在 CPU 上几秒内运行。提供 Hugging Face Spaces 在线 demo。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从化学式+空间群生成晶体结构文本（晶格参数、元素、分数坐标）
- 三阶段训练：监督微调、expert iteration、直接偏好优化（DPO）
- 附论文全部复现数据：21,568 条回答、354 个新结构、23 个 PBEsol 候选
- 8 个 notebook 覆盖从训练数据构建到声子/弹性/缺陷计算的工作流

## 适用场景

- 按目标成分与空间群采样生成候选晶体结构
- 复现论文中的太阳能吸收体筛选流程（近凸包、PBEsol/HSE06 判据）
- 在五个晶体数据库中检索匹配结构以确认新颖性
- 用提供的数据文件分析生成结构的稳定性与性质

## 场景标签

`微调` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: PROMAT is a Gemma 4 12B large language model (LLM) fine-tuned to generate crystal structures. Given a chemical formu
> L19: PROMAT is fine-tuned with low-rank adapters (LoRA) on 110,728 Materials Project crystals. In the paper's search for

## 星数曲线

```mermaid
xychart-beta
    title "material-hub/promat 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-19"]
    y-axis "stars" 3 --> 7
    line [4, 6, 6]
```

2026-12-14 4 → 2026-12-19 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `093fae296fc4` · [字段定义](../../DATASET.md)*
