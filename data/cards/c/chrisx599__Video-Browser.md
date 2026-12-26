# chrisx599/Video-Browser

⭐ 29 · Python · 推送 2026-12-23 · [GitHub](https://github.com/chrisx599/Video-Browser) · [官网](https://arxiv.org/abs/2512.23044) · 组织维护

**面向研究者的开放式网络视频浏览 AI Agent 及配套基准**

Video-Browser 是论文 Video-Browser: Towards Agentic Open-web Video Browsing 的官方代码库，实现一个自主 AI Agent，用于研究、观看并分析视频内容以回答复杂用户查询，核心机制为 Pyramidal Perception 高效视频理解。仓库同时发布 Video-BrowseComp 基准：Hugging Face 上提供 Online（210 题）与 Offline（450 题、12,189 条视频元数据）两个轨道及 BM25 参考检索脚本。Agent 经 .env 配置 API key，通过 config.yaml 控制行为，支持 CLI 与 Chainlit Web UI 两种运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自主视频浏览 Agent，实现 Pyramidal Perception 视频理解机制
- 配套 Video-BrowseComp 基准：Online/Offline 两轨道，共 12,189 条视频语料
- 提供 BM25 参考检索与按 ID 下载单个 MP4 的脚本
- 支持 CLI 与 Chainlit Chat UI 两种运行方式

## 适用场景

- 让 Agent 自主检索并观看网络视频回答复杂问题
- 在 Video-BrowseComp 基准上评测视频深度研究 Agent
- 下载离线视频语料做检索与 Agent 集成实验

## 场景标签

`模型评测` `科研工具` `多模态` · 领域:评测与运维

## 证据(README 行号)

> L3: VideoBrowser is an autonomous AI agent designed to research, watch, and analyze video content to answer complex user
> L17: The Online and Offline tracks are available on Hugging Face. You can run the reference BM25 search using only the v

## 星数曲线

```mermaid
xychart-beta
    title "chrisx599/Video-Browser 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-27 29 → 2026-12-26 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d788ef19bddd` · [字段定义](../../DATASET.md)*
