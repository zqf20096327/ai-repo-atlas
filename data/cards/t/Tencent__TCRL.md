# Tencent/TCRL

⭐ 6 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/Tencent/TCRL) · [官网](https://cloud.tencent.com/document/product/589/139320) · 组织维护 · 中文 README

**面向开发者的腾讯云 TCRL 无服务器后训练 SDK**

腾讯云 TCRL（Reinforcement Learning 服务）的官方 Python SDK，提供 LoRA 微调、采样/推理、checkpoint 管理与 CLI。用户在本地编写数据、损失函数与训练循环，重计算通过 API 提交到云端 GPU 集群执行；LoRA 适配器可下载、发布到 Hugging Face。协议兼容 Tinker SDK wire protocol，checkpoint 以 tcrl:// 路径表示。需 Python >= 3.11 与 tml- 前缀 API key，配套 tcrl-cookbook 提供 SFT/偏好优化/RL 配方。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LoRA 训练客户端支持自定义 loss、reward 与训练循环
- 采样客户端支持 temperature、top_k/top_p、stop sequences 等参数
- checkpoint 全生命周期管理 CLI，含 push-hf 发布到 Hugging Face
- Future-based 并发与同步/异步双 API

## 适用场景

- 无自有 GPU 时提交 LoRA 微调与 RL 后训练任务到云端
- 管理训练 run 与 checkpoint 并发布适配器权重
- 通过 cookbook 配方跑通 SFT/偏好优化/RL 训练流程

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L8: **The official Python SDK for TCRL (Tencent Cloud Reinforcement Learning)** — the cloud-native, serverless post-trai
> L20: TCRL is a **serverless post-training service**: you keep control of the algorithm, the cloud takes care of the infr

## 星数曲线

```mermaid
xychart-beta
    title "Tencent/TCRL 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-22"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-18 6 → 2026-12-22 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `aca60c2a2724` · [字段定义](../../DATASET.md)*
