# HumanCompatibleAI/tensor-trust

⭐ 85 · Python · BSD-2-Clause · 推送 2026-11-29 · [GitHub](https://github.com/HumanCompatibleAI/tensor-trust) · [官网](https://tensortrust.ai/paper) · 组织维护

**提示注入攻防在线游戏，为对抗性 ML 研究收集数据**

Tensor Trust 网页游戏的源代码与数据清洗流水线：玩家在游戏中进行提示注入攻防，产生的数据用于对抗性机器学习研究，数据集对外开放。技术上为 Django Web 应用，使用 Redis、Postgres、Tailwind CSS（经 django-tailwind 由 Node 端编译器生成样式）、Django Silk 性能查看界面，提供管理后台账号创建流程。README 给出本地开发环境安装步骤与基于 GCP（Cloud Run/Cloud SQL/Cloud Memorystore/Cloud Storage/Cloud Build）的部署流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 网页游戏 + 数据清洗流水线的完整源代码
- 研究数据集对外开放，并附 BibTeX 引用条目
- Django 应用：数据库迁移、超级用户创建、管理后台
- 预配置 GCP 部署流程（Cloud Run 等）

## 适用场景

- 通过玩游戏参与提示注入攻击研究数据的收集
- 复用其开放数据集做提示注入对抗研究
- 本地部署开发副本研究其 Django/Redis 实现方案

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: ## A prompt injection attack game to collect data for adversarial ML research
> L5: This is the source code for the Tensor Trust web game and data cleaning pipeline. See the paper website for more det
> L38: Django handles database management with `Models`, which we define in `src/promptgame/gameui/models.py`. Whenever

## 星数曲线

```mermaid
xychart-beta
    title "HumanCompatibleAI/tensor-trust 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 84 --> 86
    line [85, 85]
```

2026-12-09 85 → 2026-12-10 85（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `03f7494294d0` · [字段定义](../../DATASET.md)*
