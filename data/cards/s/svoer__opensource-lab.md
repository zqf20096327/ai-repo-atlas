# svoer/opensource-lab

⭐ 7 · HTML · 推送 2026-12-31 · [GitHub](https://github.com/svoer/opensource-lab) · [官网](https://www.youtube.com/@opensource-lab) · 个人维护

**本地 AI 与自托管 YouTube 频道的测试脚本与基准数据集**

法语区 YouTube 频道 OPENSOURCE LAB 的配套文件仓库：围绕自由软件、本地 AI 与自托管，公开每期视频使用的安装脚本、配置、测试文件、基准测试（bancs de test）与原始结果。仓库按 episodes（每期一个文件夹）与 bancs（可复用基准）组织；基准通过 OpenAI 兼容 API 在运行模型的本地机器上执行，含日常任务 agent 测试、24 题自动判分网格与多并发 tokens/s 吞吐测量。测试文档为虚构内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个可复用基准：日常任务 agent 测试、24 题自动判分、1/2/4 并发吞吐测量
- 每期视频的脚本、配置与模型原始回答全部公开，便于在家复现
- 基准通过 OpenAI 兼容 API（llama.cpp、LM Studio、Ollama 等）对接本地模型
- 覆盖 RTX 3060 12GB 等消费级硬件上的本地模型实测数据

## 适用场景

- 下载脚本在自己机器上复跑基准并与公开结果对比
- 查找在 12GB 显卡上运行本地大模型的实操配置
- 了解本地 AI 部署与自托管软件的实测流程

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Les fichiers de la chaîne YouTube **OPENSOURCE LAB** : logiciels libres, IA locale et auto-hébergement, installés ch
> L11: |bancs/|Les bancs de test réutilisables d'une vidéo à l'autre|
> L24: Chaque banc se passe sur la machine où tourne ton modèle, derrière une API compatible OpenAI (llama.cpp, LM Studio,

## 星数曲线

```mermaid
xychart-beta
    title "svoer/opensource-lab 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-30", "2027-01-01"]
    y-axis "stars" 3 --> 8
    line [4, 7, 7]
```

2026-12-21 4 → 2027-01-01 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `40eb4e102f57` · [字段定义](../../DATASET.md)*
