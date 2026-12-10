# redchupa/ai-security

⭐ 3 · Python · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/redchupa/ai-security) · 组织维护

**给本地跑得动的 LLM 做无训练行为修改的工具**

Heretic 的社区延续仓库，提供无需训练的语言模型修改：基于对比示例提示与打分器，配合 Optuna TPE 超参优化器与可插拔 modifier（默认 ARA，另含 abliteration），压制拒答、减少 slop/谄媚等。默认删除审查，支持密集、多模态、MoE 与混合架构模型；处理结果可保存、上传 Hugging Face、跑基准。带 scorer/modifier 插件机制与可复现模型清单（Grimoire）收集命令。需 Python 3.10+ 与 PyTorch 2.6+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无训练模型修改：通过示例提示与 scorer 优化行为
- 可插拔 scorer/modifier 插件，支持自定义打分器
- 可复现模型：reproduce.json 清单可自动重建模型
- heretic --collect-reproducibles 收集公开复现清单到本地

## 适用场景

- 在本地游戏 PC 上对开源模型做去审查处理
- 按配置文件调整模型的话风、长度或情感对齐
- 将修改后的模型连同复现清单上传 Hugging Face

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L21: ### Training-free language model modification
> L42: Heretic is a unique tool that lets you do what only corporations with access
> L122: Heretic steers model behavior by optimizing one or multiple scores. Scores are

## 星数曲线

```mermaid
xychart-beta
    title "redchupa/ai-security 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `1d74fb95b005` · [字段定义](../../DATASET.md)*
