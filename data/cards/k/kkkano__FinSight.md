# kkkano/FinSight

⭐ 66 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/kkkano/FinSight) · 个人维护 · 中文 README

**为投资者与研究者提供证据可溯源的 AI 金融研究工作台**

FinSight AI 是一个多智能体金融研究平台：首席研究员 Agent 动态规划步骤，向 7 个专项角色（价格、技术面、基本面、新闻、宏观、风险、深度检索）并行分发任务。每条引用、财务表格与图表绑定原始数据记录并提供可点击引文；量化计算在 Docker 网络隔离沙箱中运行；报告经只读事实校验；预测记录以公开 US20 基准账本呈现。技术栈为 FastAPI、React 19、PostgreSQL 16（pgvector）。明示不支持组合管理、选股、回测与自动交易，输出不构成投资建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生工具调用循环驱动 7 个并行专家 Agent 的自主研究流程
- 数据绑定 ECharts 图表与静态净化 SVG 示意图，支持 SVG/PNG/CSV 导出
- 网络隔离 Docker Python 沙箱执行量化脚本
- 只读事实校验、行内引文与公开 US20 五日预测账本

## 适用场景

- 对个股做带引文溯源的多角度基本面与技术面研究
- 实时查看行情仪表盘并发起一键 Ask AI 深度研究
- 查询公开基准与个人预测的留痕记录
- 自托管部署一套内部投研工具

## 场景标签

`多智能体` `RAG` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L26: **FinSight AI** runs on a single **native tool-calling research runtime** where every quote, financial table, chart
> L63: - **Autonomous Multi-Role Research** — A lead researcher plans steps dynamically and fans out parallel tasks across
> L112: Requires **Python 3.11+**, **Node.js 24+**, **PostgreSQL 16 (`pgvector`)**, and any OpenAI-compatible LLM API.

## 星数曲线

```mermaid
xychart-beta
    title "kkkano/FinSight 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-03", "2026-12-17", "2026-12-24"]
    y-axis "stars" 62 --> 67
    line [63, 64, 65, 66, 66]
```

2026-11-25 63 → 2026-12-24 66（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `43fc660fab4e` · [字段定义](../../DATASET.md)*
