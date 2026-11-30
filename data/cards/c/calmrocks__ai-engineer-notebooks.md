# calmrocks/ai-engineer-notebooks

⭐ 764 · Jupyter Notebook · MIT · 推送 2026-11-28 · [GitHub](https://github.com/calmrocks/ai-engineer-notebooks) · [官网](https://www.calm.rocks/resources/career-development/transition-fde-ai-engineer/) · 个人维护

**AI 工程师/FDE 技能的免框架 Colab 实操教程集**

面向转型 AI Engineer/FDE 角色的后端与全栈工程师的可运行 Colab notebook 教程：从模型 API、结构化输出、工具调用、RAG、评测（LLM-as-judge、回归评测）、agent 循环与护栏、LoRA 微调、提示注入安全、LLMOps 到推理服务，全部用原始 API 而非框架实现。默认运行在免费 Groq API 上；GPU 相关主题（LoRA、自托管服务）采用概念讲解加可选 Colab-GPU 附录的模式，每个 notebook 自包含并附练习。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免框架实现：agent 循环、RAG、评测均用原始 API 调用编写
- 评测贯穿全程（golden sets、LLM as judge、回归评测作为 CI）
- 免费 Groq API 端到端运行，无需信用卡
- 四个端到端案例研究：客服助手调试、pipeline-vs-agent 成本对比、红队基准、deepfake 合规测试

## 适用场景

- 后端工程师转型 AI Engineer/FDE 岗位前系统学习应用层 LLM 技能
- 在接触 LangChain 等框架之前先理解底层 API 模式
- 准备 AI 工程岗位面试中的系统设计与评测问题

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L11: Runnable Colab notebooks for the **AI Engineer / Forward Deployed Engineer (FDE)**
> L49: Work top to bottom. Each notebook is self-contained (installs its own
> L167: - **Raw model APIs, no frameworks.** Patterns are durable; wrappers churn.

## 星数曲线

```mermaid
xychart-beta
    title "calmrocks/ai-engineer-notebooks 星数(近 25 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30"]
    y-axis "stars" 704 --> 769
    line [712, 714, 716, 718, 720, 721, 709, 741, 743, 745, 746, 747, 748, 749, 750, 751, 754, 755, 756, 757, 758, 759, 761, 763, 764]
```

2026-10-28 712 → 2026-11-30 764（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `ed85a582bdbd` · [字段定义](../../DATASET.md)*
