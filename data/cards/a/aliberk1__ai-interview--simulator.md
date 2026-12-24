# aliberk1/ai-interview--simulator

⭐ 3 · Python · 推送 2026-12-24 · [GitHub](https://github.com/aliberk1/ai-interview--simulator) · 个人维护

**面向求职者的实时可打断 AI 技术面试模拟器**

基于 LangGraph、FastAPI、PostgreSQL(pgvector) 与 WebRTC/WebSocket 的自主技术面试模拟系统：解析候选人 PDF 简历并按语义分块嵌入 pgvector，结合简历真实项目生成问题；支持 Web Audio VAD 检测打断并即时停止语音/视频流，经 interrupt 节点生成适配新上下文的恢复回答。语音与头像合成完全依赖 ElevenLabs 与 HeyGen 外部 API，不包含本地模型；未配置 API key 时以确定性 RAG 向量和模拟模式端到端运行。提供 5 种角色模板、3 种面试官人格、评分报告、代码沙箱与 AI 复盘教练。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pgvector RAG 基于候选人简历生成面试问题与 CV↔JD 差距分析
- VAD 驱动的实时打断（barge-in）处理，毫秒级停止 ElevenLabs/HeyGen 流
- 隔离限时沙箱运行候选人代码并返回单元测试结果
- 5 维评分报告、Replay 时间线与逐轮 AI 教练分析

## 适用场景

- 求职前用模拟技术面试练习真实项目问题的回答
- 在模拟中练习打断面试官、应对追问的临场表达
- 用代码沙箱完成现场编码题并查看测试结果
- 复盘面试记录，获取 AI 对薄弱轮次的改进建议

## 场景标签

`RAG` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: **LangGraph**, **FastAPI**, **PostgreSQL (`pgvector`)** ve **WebRTC / WebSocket** tabanlı, gerçek zamanlı **söz kesi
> L5: Adayın PDF özgeçmişini anlamlı bölümlere (`Summary`, `Experience`, `Projects`, `Skills`, `Education`) ayırarak `pgve

## 星数曲线

```mermaid
xychart-beta
    title "aliberk1/ai-interview--simulator 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `88b257255d02` · [字段定义](../../DATASET.md)*
