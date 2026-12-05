# Oathbreaker-AI/oathburn

⭐ 205 · Python · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/Oathbreaker-AI/oathburn) · [官网](https://oathbreaker.ai) · 组织维护

**为开源权重 LLM 自动去除拒答行为，无需训练**

Oathburn 是 Heretic 的维护分支，通过 ARA/abliteration 修改模型参数来移除拒答与审查，也可配置用于减少冗词、谄媚、缩短回复等行为。工作方式是 Optuna 驱动的 TPE 优化搜索，以拒答率和 KL 散度作为默认评分。支持稠密、多模态、MoE 与混合架构模型，提供可复现模型清单（约 9 KB/个）与 Heretic 2.x 配置/插件/环境变量的兼容迁移。需要 Python 3.10+ 与 PyTorch 2.6+，大模型运行依赖较大 GPU 显存；维护方另提供 OpenAI 兼容的托管 API。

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

- 无训练方式移除拒答，支持 ARA 与 abliteration 两种修改器
- 可自写 scorer 插件定义要优化或抑制的行为
- 可复现模型：清单含环境校验与权重哈希验证
- 与 Heretic 2.x 配置文件、插件、环境变量向后兼容

## 适用场景

- 在自己硬件上对开源模型做 abliteration 去拒答处理
- 为已有模型移除特定行为倾向并导出可复现仓库
- 通过托管 API 直接调用已去拒答的模型

## 场景标签

 · 领域:LLM 基础设施/模型修改工具

## 证据(README 行号)

> L18: Oathburn is a maintained fork of Heretic,
> L213: Oathburn combines a pluggable modifier (interface in
> L215: by Optuna. The optimizer searches for the modifier

## 星数曲线

```mermaid
xychart-beta
    title "Oathbreaker-AI/oathburn 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 73 --> 217
    line [85, 120, 161, 183, 205]
```

2026-11-30 85 → 2026-12-05 205（+120）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `d8dd966a758e` · [字段定义](../../DATASET.md)*
