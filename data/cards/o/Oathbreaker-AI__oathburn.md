# Oathbreaker-AI/oathburn

⭐ 469 · Python · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/Oathbreaker-AI/oathburn) · [官网](https://oathbreaker.ai) · 组织维护

**给本地跑得动的开源 LLM 自动去拒答、改行为，免训练**

从 Heretic 分叉维护的模型修改工具：无需训练，通过参数搜索（TPE/Optuna 优化器）配合 ARA 或 abliteration 两种修改器，自动定位并修改模型中与拒答相关的成分，默认去除拒答与审查，也可换配置文件减少套话、谄媚、幽默或缩短回复。用户需自备 PyTorch 环境，处理后可保存、上传 Hugging Face 或复现字节级一致模型。维护方另提供 OpenAI 兼容的托管 API 供直接调用成品。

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

- 免训练的 abliteration/ARA 自动修改，默认去除拒答与审查
- scorer 插件机制，可自定义并共优化多个行为指标
- 可复现模型：manifest 约 9KB，字节级重建通常只需数分钟
- Heretic 2.x 配置文件、插件与检查点兼容（drop-in 替换）

## 适用场景

- 对自己能本地跑的模型批量生成 abliterated 版本并上传 Hugging Face
- 按配置文件把模型的套话、谄媚、过长回复等行为调短调少
- 用 9KB manifest 库重建或验证他人发布的可复现模型

## 场景标签

 · 领域:LLM 基础设施/模型修改

## 证据(README 行号)

> L1: Oathburn: remove refusals from open-weight LLMs, no training required. A maintained fork of Heretic, by Oathbreaker.
> L12: ### Automatic abliteration and refusal removal for language models
> L18: Oathburn is a maintained fork of Heretic,

## 星数曲线

```mermaid
xychart-beta
    title "Oathbreaker-AI/oathburn 星数(近 12 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 47 --> 507
    line [85, 120, 161, 183, 205, 213, 302, 356, 394, 416, 449, 469]
```

2026-11-30 85 → 2026-12-14 469（+384）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `de4e36e3dc9f` · [字段定义](../../DATASET.md)*
