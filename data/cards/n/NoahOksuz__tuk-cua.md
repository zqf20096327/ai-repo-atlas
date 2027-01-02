# NoahOksuz/tuk-cua

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/NoahOksuz/tuk-cua) · 个人维护

**4B 计算机使用模型 tuk-cua-4B 的完整训练/评测代码**

tuk-cua-4B/9B 计算机使用模型的完整复现工程：代码定义 108 个桌面任务族的生成器、在 Ubuntu 虚拟机中用 27B 教师模型采集轨迹并以程序化检查器过滤、LoRA SFT 训练与合并脚本，以及自建 OSWorld-Verified 评测框架（protocol P）与评分器。输入桌面截图与任务，输出鼠标键盘操作。面向想复现、微调或评测计算机使用模型的研究者。需消费级 GPU（约 RTX 4090，训练约 11 小时）；教师轨迹源自 CC-BY-NC-4.0 模型，商用前需核查条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 108 个代码定义的桌面任务族生成器，含程序化检查器与 OSWorld 污染防护
- 27B 教师在真实 Ubuntu VM 中采集轨迹，仅保留检查器验证的片段
- LoRA SFT 训练配方与逐层 FP32 合并脚本，单张 RTX 4090 约 11 小时
- 自建 OSWorld-Verified (protocol P) 评测框架与评分器

## 适用场景

- 从头复现 tuk-cua-4B 的任务生成、数据采集与训练流程
- 用 protocol P 框架评测自己的计算机使用模型
- 基于该配方对其他基座模型做 GUI agent 微调

## 场景标签

`GUI 自动化` `模型评测` `微调` · 领域:效率与自动化

## 证据(README 行号)

> L19: **Give it a screenshot and a task.** It clicks, types, scrolls and drags its way through Chrome, LibreOffice,
> L85: Code for **tuk-cua-4B**, a 4B-parameter computer-use model built on
> L102: |`eval/osworld/`|our OSWorld harness: the Holo function-calling agent (`holo/`), `run_multienv_holo.py`, `lib_run_

## 星数曲线

```mermaid
xychart-beta
    title "NoahOksuz/tuk-cua 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0c3976b6e3df` · [字段定义](../../DATASET.md)*
