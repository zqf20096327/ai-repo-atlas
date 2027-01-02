# PavelDemyanenko/nexile-interior-ai

⭐ 16 · Java · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/PavelDemyanenko/nexile-interior-ai) · 个人维护

**自托管 AI 室内设计应用：重绘房间照片并返回可购买商品**

开源室内设计系统：用户上传房间照片，ReAct 代理（LangGraph4j + Spring AI，最多 10 次迭代）在保留房间几何布局的前提下按选定风格重绘家具，并通过 pgvector 嵌入检索返回带价格与链接的真实目录商品。关键机制包括多 vision 调用多数投票的房间分析、代码化的确定性规划层，以及两项独立结果检查（商品可见性、家具位移 PASS/FAIL）。Docker Compose 一键启动，mock 模式无需任何外部 API key；附 Kotlin Multiplatform Android 客户端，APK 发布于 Releases。AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ReAct 代理（LangGraph4j + Spring AI），状态存 PostgreSQL 可恢复
- 多 vision 调用多数投票的房间分析，确定性规划层计算商品角色与地面区域
- pgvector（HNSW 索引）嵌入检索匹配真实目录商品
- 两项独立结果检查：商品可见性与家具位移（均 fail-open）

## 适用场景

- 把房间照片重绘成指定风格的室内设计
- 在设计图中搭配带价格和购买链接的真实家具
- 自托管运行并在 mock 模式下无 key 试用

## 场景标签

`图像生成` `语义搜索` · 领域:内容生成

## 证据(README 行号)

> L9: **Interior AI** превращает фотографию комнаты в готовый дизайн-проект: перекрашивает и переставляет мебель в выбранн
> L22: - **ReAct-агент** (LangGraph4j + Spring AI): рассуждение → вызов инструмента → наблюдение, до 10 итераций, состояни
> L118: - **ReAct agent** (LangGraph4j + Spring AI): reason → tool call → observe, up to 10 iterations, state checkpointed

## 星数曲线

```mermaid
xychart-beta
    title "PavelDemyanenko/nexile-interior-ai 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 15 --> 18
    line [16, 17, 16, 16]
```

2026-12-26 16 → 2027-01-02 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f276d59acc6e` · [字段定义](../../DATASET.md)*
