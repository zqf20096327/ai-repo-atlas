# pinellolab/chorus

⭐ 73 · Python · MIT · 推送 2026-11-16 · [GitHub](https://github.com/pinellolab/chorus) · 组织维护

**基因组深度学习模型统一接口：自然语言或 Python 做变异效应预测**

Chorus 将 Enformer、Borzoi、ChromBPNet、AlphaGenome 等八个基因组深度学习模型封装到一个 Python API 中，预测基因变异对染色质可及性、转录因子结合、组蛋白修饰和基因表达的影响，并给出相对参考群体的 effect/activity 百分位。每个 oracle 运行在独立 conda 环境中，权重预镜像到自有 HuggingFace org。另提供含 27 个工具的 MCP 服务器，可在 Claude Code 中用自然语言驱动分析。默认全量安装需约 100 GB 磁盘，源码安装（未发布到 PyPI）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 Python API 统一接入八个基因组深度学习模型
- 27 个 MCP 工具支持通过 Claude 以自然语言执行分析
- 每条预测附带对照采样 SNP 群体的 effect/activity 百分位
- 每个 oracle 独立 conda 环境，权重与参考数据预镜像

## 适用场景

- 对 GWAS 或临床变异做特定细胞类型的调节效应预测
- 不知道相关组织时筛选变异影响最强的细胞类型
- 用自然语言让 agent 跑批量 VCF 变异打分
- 在多个 oracle 间交叉验证同一变异的预测结果

## 场景标签

 · 领域:生物信息学/调控基因组学

## 证据(README 行号)

> L114: Eight genomic deep-learning models — Enformer, Borzoi, ChromBPNet/BPNet, Cherimoya/CATv1, Sei, LegNet, EPInformer-
> L118: Each oracle runs in its own conda environment (no TF/PyTorch/JAX dependency hell), every weight + reference + back
> L95: That's it. No more boilerplate, no juggling oracle APIs — chorus exposes **27 MCP tools** (full list) covering pred

## 星数曲线

```mermaid
xychart-beta
    title "pinellolab/chorus 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 71 --> 74
    line [72, 73, 72, 73, 73]
```

2026-12-03 72 → 2027-01-02 73（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `1d77e34064b3` · [字段定义](../../DATASET.md)*
