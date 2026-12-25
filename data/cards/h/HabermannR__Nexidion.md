# HabermannR/Nexidion

⭐ 21 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/HabermannR/Nexidion) · 个人维护

**自托管隐私优先知识库，可选 AI 后台任务代理**

自托管的多用户知识库 Web 应用，后端 Python/Flask+PostgreSQL，前端 React，通过 Docker 部署。功能包括多 vault 隔离、树形笔记、Markdown 编辑、版本历史、PDF 导入与 UUID 内链。默认零外部网络请求；AI 部分是可选的后台 Task Runner，需配置 OpenAI 兼容 API 或指向本地 LLM，用于重组织笔记、子树摘要和批量修改，不启用则完全离线运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 vault 多用户隔离，JWT 认证与管理后台
- 默认零外部网络请求，LLM 连接需显式 opt-in
- 可选后台 AI Task Runner：重组织、摘要、批量修改
- UUID 内链系统，重命名节点不破坏链接

## 适用场景

- 在家庭 NAS 或 VPS 上自托管个人敏感笔记
- 多成员环境隔离管理不同知识库
- 配置本地 LLM 后用后台代理整理和摘要笔记

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L7: This repository contains the full source code for the Nexidion application, including the Python/Flask backend, Reac
> L31: * **Verifiable Privacy:** The application is designed to have **zero external network calls by default**. Any conne
> L42: * **Optional AI Agent Runner:** An autonomous background worker that can reorganize notes, summarize subtrees, or e

## 星数曲线

```mermaid
xychart-beta
    title "HabermannR/Nexidion 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-26 21 → 2026-12-25 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4e64342c8381` · [字段定义](../../DATASET.md)*
