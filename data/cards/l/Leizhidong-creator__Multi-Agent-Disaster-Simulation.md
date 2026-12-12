# Leizhidong-creator/Multi-Agent-Disaster-Simulation

⭐ 10 · Python · MIT · 推送 2026-08-31 · [GitHub](https://github.com/Leizhidong-creator/Multi-Agent-Disaster-Simulation) · 个人维护 · 中文 README

**面向城市人群风险治理的快慢思考多智能体仿真系统**

基于 Agent-Based Modeling 的人群仿真与风险治理系统：NumPy 向量化社会力模型高频推进群体状态（Fast Brain），密度/速度/冲突超阈值时事件触发 Slow Brain，经 ChromaDB+LangChain RAG 检索本地消防规范与案例，生成带证据来源的干预参数；再以同随机种子成对复跑验证中央护栏、单向导流、出口拓宽等策略效果。提供 FastAPI 服务与 PDF 报告导出，未配置 LLM Provider 时自动回退到本地确定性推理器，无 Key 也可运行物理仿真。面向科研与城市公共安全治理场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Fast-Slow 双脑架构：高频物理仿真与事件触发的 LLM 推理解耦
- ChromaDB + LangChain RAG 将风险上下文映射到规则与案例证据
- 同种子反事实复演输出峰值密度、出口通过率等成对对比指标
- 无 Key 本地模式：不配置 LLM 仍可运行仿真与干预比较

## 适用场景

- 复现高密度人群场景的拥堵形成与疏散过程
- 对疏散管控策略做同种子对照实验验证
- 基于本地消防规范知识库生成可追溯的风险诊断报告

## 场景标签

`多智能体` `RAG` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L19: 面向高密度人群场景中**风险识别滞后、规范检索与疏散推演相互割裂**的问题，智演 Agent 构建“实时仿真—风险诊断—规范检索—干预复演”的多智能体治理闭环。系统以向量化社会力模型持续推进群体状态，在风险阈值触发时调度 Slow
> L31: **Slow Brain：证据增强推理。** `slow_brain.py` 组织 Agent 的感知、情绪、意图、对话与动作；`rag.py` 将风险上下文映射到规则、案例和研究材料，再由诊断链生成带证据来源的干预参数。未配置 
> L39: 3. **证据增强风险诊断。** 针对消防规范、事故案例与疏散研究分散的问题，构建 ChromaDB + LangChain RAG 链路，把指标、行为与检索证据共同写入诊断报告。

## 星数曲线

```mermaid
xychart-beta
    title "Leizhidong-creator/Multi-Agent-Disaster-Simulation 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-09 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `68a2d811f193` · [字段定义](../../DATASET.md)*
