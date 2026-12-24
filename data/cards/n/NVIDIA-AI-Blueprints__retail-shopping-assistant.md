# NVIDIA-AI-Blueprints/retail-shopping-assistant

⭐ 117 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/NVIDIA-AI-Blueprints/retail-shopping-assistant) · 组织维护

**给开发者的零售购物 AI 助手参考实现蓝图**

NVIDIA 发布的零售购物顾问参考蓝图：基于 LangChain Deep Agents（LangGraph 运行时）的多智能体架构，用户可输入文字或上传图片/视频进行商品搜索，内置含真实图片、价格、尺码的示例商品目录，检索由目录服务做确定性嵌入搜索与排序，购物车金额由代码计算而非生成。默认部署在 NVIDIA 托管端点（无需本地 GPU），也可自备 GPU 用 vLLM 本地部署模型；提供五个 Jupyter 笔记本覆盖部署、可观测性、评测与性能测量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多智能体架构：Orchestrator、目录检索、记忆检索、Guardrails、UI 五个服务
- 图片与视频理解（Nemotron 3.5 Super VL）与确定性目录检索
- SSE 流式响应与逐轮可观测性（skill 执行、prompt、工具拒绝原因）
- 可选内容安全与话题控制 guard 模型，默认关闭

## 适用场景

- 搭建面向购物者的对话式商品搜索与推荐助手
- 把蓝图指向自有商品目录数据并复用检索契约
- 用笔记本学习多智能体部署的追踪、评测与性能测量

## 场景标签

`多智能体` `RAG` `LLM 可观测性` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L21: The Retail Shopping Assistant is a reference conversational shopping advisor
> L42: - **Natural-language product search** — the agent plans the query, the catalog retrieves deterministically
> L62: |**Orchestrator**|The Deep Agents turn: skill activation, tool dispatch, grounded response assembly|

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA-AI-Blueprints/retail-shopping-assistant 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 108 --> 117
    line [109, 110, 111, 110, 111, 112, 113, 114, 115, 116, 116]
```

2026-11-25 109 → 2026-12-24 116（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `dfee0571afc6` · [字段定义](../../DATASET.md)*
