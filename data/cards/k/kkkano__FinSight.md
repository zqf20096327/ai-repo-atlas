# kkkano/FinSight

⭐ 66 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/kkkano/FinSight) · 个人维护 · 中文 README

**给投资者的证据可溯源 AI 财报与市场研究平台**

基于多角色 agent 的金融研究平台：主研究员 agent 动态规划步骤并分派给 7 类专家角色（价格/技术面/基本面/新闻/宏观/风险/深度搜索），回答中的论断链接到原始财报与市场数据来源，报告经只读事实验证；量化脚本在网络隔离的 Docker 沙箱中运行，图表直接绑定原始数据句柄；个人预测与公开 US20 基准分账本记录。明确不覆盖组合管理、选股、回测与自动交易。提供在线版与 Docker Compose 自托管。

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

- 多角色 agent 研究流程：主研究员分派 7 类专家任务
- 论断级引用与只读事实验证，预测按 ID 可回溯核验
- 量化计算运行于网络隔离的 Docker Python 沙箱
- 60 条固定评测基准与独立评分器（tests/agent_eval）

## 适用场景

- 围绕财报与市场数据提问并追踪结论随证据更新
- 在自托管的私有环境里做公司对比与个股查看
- 记录个人预测并在事后按 ID 审阅结果

## 场景标签

`多智能体` `RAG` `金融量化` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L17: After signing in, ask a question in Chat, such as “Can growth in Apple’s services offset a decline in hardware?” Se
> L51: - **Autonomous Multi-Role Research** — A lead researcher plans steps dynamically and fans out parallel tasks across
> L53: - **Isolated Python Quant Worker** — Quantitative scripts run inside a network-isolated Docker sandbox backed by a 

## 星数曲线

```mermaid
xychart-beta
    title "kkkano/FinSight 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-17", "2026-12-28"]
    y-axis "stars" 63 --> 67
    line [64, 65, 66, 66]
```

2026-11-29 64 → 2026-12-28 66（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `fd1f4a1a508a` · [字段定义](../../DATASET.md)*
