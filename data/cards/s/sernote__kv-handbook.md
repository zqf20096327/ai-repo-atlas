# sernote/kv-handbook

⭐ 24 · MDX · MIT · 推送 2026-12-29 · [GitHub](https://github.com/sernote/kv-handbook) · [官网](https://kvhandbook.tech) · 个人维护

**面向工程师的 LLM 前缀与 KV 缓存交互式手册**

一本关于 LLM 前缀与 KV 缓存的交互式工程参考手册，共 8 章、25 个交互图表，内容涵盖从 4 KiB NVMe 页、注意力机制协同设计（MLA、Mamba/SWA）到推理引擎路由、MCP 多轮 agent、安全与单位经济学。附带 3 个可在 NVIDIA RTX PRO 6000 Blackwell GPU 上复现的 vLLM 基准脚本（notebooks/ 目录）及原始 JSON 输出。基于 Astro/MDX/React 构建，纯静态站点部署至 GitHub Pages，提供英文与俄文双语及 /llms.txt 的 agent 可读层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 章 + 25 个交互图表，覆盖缓存机制到 ROI 分析
- 3 个可复现 GPU 基准实验，脚本与原始 JSON 输出公开
- 提供 /llms.txt 与逐章 index.md 的 agent 可读 Markdown/JSON 层
- 章节、模拟器、反模式规则均有稳定短链永久链接

## 适用场景

- 学习 LLM 推理中前缀缓存与 KV 缓存的工作原理
- 复现实验脚本对比 vLLM APC 配置的基准结果
- 为 agent 检索提供结构化的缓存反模式规则

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L1: # The Prefix & KV Caching Handbook
> L11: An interactive engineering reference on LLM **Prefix & KV Caching** — from 4 KiB NVMe pages (`MFlashKV`), attention
> L13: - **8 chapters** with live math, diagrams, and **25 interactive figures**

## 星数曲线

```mermaid
xychart-beta
    title "sernote/kv-handbook 星数(近 6 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 25
    line [13, 20, 21, 23, 24, 24]
```

2026-12-26 13 → 2027-01-02 24（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `83f6bc90a72c` · [字段定义](../../DATASET.md)*
