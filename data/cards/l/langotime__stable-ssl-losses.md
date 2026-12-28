# langotime/stable-ssl-losses

⭐ 4 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/langotime/stable-ssl-losses) · 个人维护

**SSL/JEPA 防坍缩损失选型指南与 PyTorch 参考实现**

面向自监督表征学习研究者：给出对称多视图 JEPA/SSL（LeJEPA/VISReg/VICReg 范式）损失的决策树、选型表与诊断清单，并随附仅依赖 PyTorch 的损失参考实现与配对训练投影头。核心机制是零调参（zero-sweep）固定配方加基准对照，配合 Lean 4 形式化证明、CPU 可复现的 Hugging Face 嵌入库，以及供编码/研究 Agent 加载的 SKILL.md 路由技能。实验范围限单 GPU 的中小规模设置；非对称预测式 JEPA 与重建类目标超出范围。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 MMSE-LW、CC-PR、Shared Gaussianization、Spherical log-SWD、InfoNCE 等损失及选型决策树
- Lean 4 形式化证明由 CI 机器校验（零 sorry、零项目公理）
- 嵌入库与检查点托管在 Hugging Face，可在笔记本 CPU 上无 GPU、无 PyTorch 地测试探针
- 提供 SKILL.md 供 AI Agent 渐进式路由到逐损失文档与精度护栏

## 适用场景

- 为新数据集或模态快速选择无需调 λ 的 SSL 损失配方
- 在 CPU 上复现论文基准表或测试新的线性探针假设
- 训练前按诊断清单检查小批量协변性退化与坍缩指标
- 让编码 Agent 按精确护栏实现指定损失

## 场景标签

`教程课程` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L21: ## Scope: Symmetric Multi-View JEPA & SSL (LeJEPA-style)
> L36: Here, **"zero-sweep"** means running a fixed `(loss, paired training projector)` recipe without tuning loss weights
> L97: - **AI-agent native & multi-family reviewed:** Load **`SKILL.md`** in any coding or research agent for progressive 

## 星数曲线

```mermaid
xychart-beta
    title "langotime/stable-ssl-losses 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-28"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-27 4 → 2026-12-28 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `a8016cbd86c1` · [字段定义](../../DATASET.md)*
