# Oathbreaker-AI/oathburn

⭐ 568 · Python · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/Oathbreaker-AI/oathburn) · [官网](https://oathbreaker.ai) · 组织维护

**免训练去除 LLM 拒绝行为的自动消融工具**

Oathburn 是 Heretic 的维护分支，自动对开放权重 LLM 做消融（abliteration）以移除拒绝与审查行为，无需重新训练；还支持通过配置或自写 scorer 插件调整其他行为（减少冗词、谄媚、缩短回答等）。工作流程为 ARA 或 directional ablation 修改器加 Optuna TPE 优化器，默认 100 次试验搜索最小化修改。支持多数稠密、多模态、MoE 与混合架构，提供可复现模型清单与模型卡生成。安装需 Python 3.10+ 与 PyTorch 2.6+，本地运行需要 GPU，无 GPU 可用维护方的托管 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免训练自动去除模型拒绝行为，默认 100 次试验的优化搜索
- scorer 插件机制可自定义优化目标（拒绝率、KL 散度等）
- 支持可复现模型：9 KB 清单可在匹配环境中字节级重建
- 兼容 Heretic 2.x 的配置文件、环境变量与插件

## 适用场景

- 在自己硬件上对开源模型做消融处理生成 abliterated 版本
- 将 Heretic 的既有配置与可复现模型迁移到维护分支
- 通过 scorer 插件定制模型的冗词、谄媚、回答长度等行为
- 无本地 GPU 时通过托管 API 调用已消融模型

## 场景标签

 · 领域:LLM 基础设施/模型后处理

## 证据(README 行号)

> L12: ### Automatic abliteration and refusal removal for language models
> L219: ## How Oathburn works
> L224: `modifier.py`) with a TPE-based optimizer powered

## 星数曲线

```mermaid
xychart-beta
    title "Oathbreaker-AI/oathburn 星数(近 24 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 38 --> 610
    line [85, 120, 161, 183, 205, 213, 302, 356, 394, 416, 449, 469, 482, 499, 512, 523, 527, 530, 537, 542, 550, 554, 560, 563]
```

2026-11-30 85 → 2026-12-26 563（+478）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a6cfefa688bc` · [字段定义](../../DATASET.md)*
