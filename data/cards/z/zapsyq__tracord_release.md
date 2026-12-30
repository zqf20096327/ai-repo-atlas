# zapsyq/tracord_release

⭐ 16 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/zapsyq/tracord_release) · 个人维护 · 中文 README

**面向旅行者的本地小模型多智能体行程规划与记账 App**

移动端旅行应用，集地图点亮足迹、AI 行程规划、一句话记账与攻略问答于一体。多智能体后端由 supervisor 路由意图：0.8B 级小模型做槽位填充与对话生成，行程由确定性 DFS 引擎基于真实景点/车次/航班数据规划，外层 Python 验收机制对模型输出校验并重试。RAG 攻略问答基于 Chroma 向量库，支持 txt/pdf/csv 导入。Flutter 前端 + FastAPI 后端，需自备 MySQL、Redis、两个 llama.cpp 模型服务及高德/天地图等 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 小模型槽位填充 + 确定性 DFS 规划引擎，输出含逐项费用的时间轴行程
- 0.8B 小模型经验收/重试 Harness 稳定完成多轮对话与工具调用
- 本地攻略知识库向量检索问答，支持 txt/pdf/csv 增量导入
- 提供 LoRA 微调流程（LLaMA-Factory）与回归验证脚本

## 适用场景

- 用一句话生成按天分组、含交通餐饮住宿费用的行程单
- 旅行中用自然语言快速记账并按城市查账单
- 在地图上点亮去过的城市并归档旅行记录
- 基于本地攻略文档问答景点信息

## 场景标签

`多智能体` `RAG` `文档问答` `微调` · 领域:Agent 开发

## 证据(README 行号)

> L34: ### 🧭 AI 行程规划
> L49: - 通过外层验收机制，使 0.8B 小模型也能稳定完成多轮对话与工具调用
> L77: |智能体|LangChain + LangGraph，多智能体 supervisor|

## 星数曲线

```mermaid
xychart-beta
    title "zapsyq/tracord_release 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-30"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-01 15 → 2026-12-30 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `23cfca6cc972` · [字段定义](../../DATASET.md)*
