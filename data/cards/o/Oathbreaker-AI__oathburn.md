# Oathbreaker-AI/oathburn

⭐ 499 · Python · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/Oathbreaker-AI/oathburn) · [官网](https://oathbreaker.ai) · 组织维护

**自动移除 LLM 拒答行为的免训练修改工具**

Oathburn 是 Heretic 的维护分支，对开源权重语言模型执行 abliteration：无需训练，通过 ARA 或方向消融修改模型参数来抑制拒答与审查，还可通过 scorer 插件调整其他行为（减少冗词、谄媚、缩短回答等）。内置基于 Optuna 的 TPE 优化器，默认跑 100 次试验后保存最优结果；支持 Hugging Face 上传、可复现模型清单、与 Heretic 配置/插件兼容。运行需 Python 3.10+ 与 PyTorch 2.6+，处理大模型需要 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免训练移除模型拒答，附带 ARA 与经典 abliteration 两种修改器
- scorer 插件机制可自定义行为修改目标，支持多分数共同优化
- 可复现模型：reproduce.json 清单可在匹配环境下逐字节重建模型
- 作为 Heretic 2.x 的 drop-in 替代，兼容其配置、插件与检查点

## 适用场景

- 把本地模型加工成不拒答的 abliterated 版本
- 批量调低模型冗词、谄媚等行为特征
- 在脚本或租用 GPU 上无人值守地跑模型修改任务
- 从 Heretic 迁移继续使用原有配置和插件

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L14: **Oathburn removes refusals and censorship from LLMs automatically**, and can steer
> L18: Oathburn is a maintained fork of Heretic,
> L221: Oathburn combines a pluggable modifier (interface in

## 星数曲线

```mermaid
xychart-beta
    title "Oathbreaker-AI/oathburn 星数(近 14 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 44 --> 540
    line [85, 120, 161, 183, 205, 213, 302, 356, 394, 416, 449, 469, 482, 499]
```

2026-11-30 85 → 2026-12-16 499（+414）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `8dd7649e64cf` · [字段定义](../../DATASET.md)*
