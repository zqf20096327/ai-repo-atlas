# Helsinki-NLP/Opus-MT

⭐ 888 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Helsinki-NLP/Opus-MT) · 组织维护

**开源神经机器翻译模型库与翻译 Web 服务**

基于 Marian-NMT、以 OPUS 数据训练的开源神经机器翻译工具与模型资源仓库，提供可下载的预训练翻译模型（Apache 2.0 或 CC-BY 4.0）。仓库含两套服务部署方案：基于 Tornado 的 Web 应用（提供 Web UI 与多语言对 API，由 Wikimedia 团队开发）和基于 WebSocket 的服务配置。模型下载后经 services.json 配置即可运行服务，支持 CPU 与 CUDA GPU Docker 部署；README 也列出评估数据的已知局限（测试集偏简单短句、部分模型未收敛等）。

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

- 提供可下载的预训练翻译模型，Apache 2.0 或 CC-BY 4.0 许可
- Tornado Web 应用提供 Web UI 与多语言对翻译 API
- 支持 Docker 与 CUDA GPU 容器部署
- 另含 WebSocket 服务与模型训练脚本（后者依赖 Helsinki/CSC 环境）

## 适用场景

- 自建多语言对机器翻译 Web 服务
- 通过 API 集成开源翻译模型到应用
- 下载预训练模型用于翻译研究或离线部署

## 场景标签

 · 领域:自然语言处理/机器翻译

## 证据(README 行号)

> L3: Tools and resources for open translation services
> L14: * Setup 1: a Tornado-based web application providing a web UI and API to work with multiple language pairs (develop
> L107: ## Public MT models

## 星数曲线

```mermaid
xychart-beta
    title "Helsinki-NLP/Opus-MT 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-14", "2026-12-17", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 881 --> 889
    line [882, 883, 884, 885, 886, 887, 888, 888]
```

2026-12-03 882 → 2027-01-02 888（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `966c740803a6` · [字段定义](../../DATASET.md)*
