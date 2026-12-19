# adybag14-cyber/Abliteration

⭐ 29 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/adybag14-cyber/Abliteration) · [官网](https://adybag14-cyber.github.io/Abliteration/) · 个人维护

**LLM abliteration 权重手术完整手册与配套脚本工具集**

面向安全研究者的 abliteration（从 transformer 权重中移除拒答方向）活页手册：覆盖 Arditi 2024 至 ORBA/COSMIC/SOM/SVD 等方法、可运行脚本与 C++26 CLI（estimate/apply/hook/eval），LFM3-1.7B 走查使用 Iced GUI 与 mistral.rs 推理后端。含 94 篇一手论文目录、评测基准来源追踪，以及面向 Ollama/LM Studio 用户的本地模型入门流程。Python 材料保留为历史参考，工具链以 Rust/Node 为主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- C++26 CLI 提供 estimate/bake/hook/eval 算子，无需 Python
- 94 条一手论文目录与按月更新的研究地图（2024–2026）
- 初学者路径：Ollama/LM Studio 本地模型 GGUF 导入与回滚步骤
- 支持 LoRA/QLoRA、MoE、投影方向等进阶方法文档

## 适用场景

- 授权渗透测试/固件分析场景下减少模型误拒答
- 按手册在本地对开源模型执行权重级去拒答改造
- 查阅 abliteration 方法谱系与论文原始出处
- 工厂硬件质检中的 agent 工作流安全评测

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L5: **Goal:** the most complete abliteration guide on the internet — every major **method**, **setup**, **bleeding-edge 
> L71: ## What is abliteration?
> L79: |Use case|Doc|

## 星数曲线

```mermaid
xychart-beta
    title "adybag14-cyber/Abliteration 星数(近 12 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-19"]
    y-axis "stars" 14 --> 29
    line [15, 18, 20, 21, 22, 23, 24, 25, 26, 27, 28, 28]
```

2026-11-20 15 → 2026-12-19 28（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `f5712c11054c` · [字段定义](../../DATASET.md)*
