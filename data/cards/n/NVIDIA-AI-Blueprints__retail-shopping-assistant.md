# NVIDIA-AI-Blueprints/retail-shopping-assistant

⭐ 117 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/NVIDIA-AI-Blueprints/retail-shopping-assistant) · 组织维护

**零售购物 AI 蓝图：多 agent 对话导购，支持图片/视频搜索**

NVIDIA 提供的参考级零售购物顾问蓝图，基于 LangChain Deep Agents 与开源 Nemotron 模型构建。功能覆盖自然语言商品搜索、照片/视频理解、代码计算的确定性购物车、带工具授权校验的技能体系、SSE 流式响应与逐轮可观测性。含五个服务与可选 agent 网关，附带示例商品目录，可替换为自有数据。支持 NVIDIA 托管端点（无需本地 GPU）或自托管模型；提供 5 个 notebook 指导部署、追踪、评测与性能测量。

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

- 多 agent 架构：技能激活、工具分发、基于工具证据组装回复
- 确定性检索：agent 生成查询，目录服务执行 embedding 搜索与排序
- 照片与视频理解（Nemotron 3.5 Super VL）
- 可选内容安全与话题控制 guardrails（默认关闭）

## 适用场景

- 为自有商品目录搭建对话式导购助手
- 在自托管 GPU 上部署并测量模型 TTFT 与吞吐
- 通过 agent 网关让个人购物 agent（Muse/Gemini）接入商店工具
- 按 notebook 学习部署追踪、失败排查与评测流程

## 场景标签

`聊天机器人` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L21: The Retail Shopping Assistant is a reference conversational shopping advisor
> L42: - **Natural-language product search** — the agent plans the query, the catalog retrieves deterministically
> L109: **Running the models on your own GPUs instead?** The default layout needs six

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA-AI-Blueprints/retail-shopping-assistant 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-25", "2027-01-02"]
    y-axis "stars" 109 --> 118
    line [111, 110, 111, 112, 113, 114, 115, 116, 117, 117]
```

2026-12-04 111 → 2027-01-02 117（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b34901ca35bc` · [字段定义](../../DATASET.md)*
