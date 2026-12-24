# realcodebear/qwen4-35b-rtx-4070-ti-super

⭐ 9 · HTML · 推送 2026-12-11 · [GitHub](https://github.com/realcodebear/qwen4-35b-rtx-4070-ti-super) · [官网](https://realcodebear.github.io/qwen4-35b-rtx-4070-ti-super/) · 组织维护

**在单张 16GB 显卡上运行 Qwen4-35B 的实操笔记与脚本合集**

记录团队在一台家用游戏 PC（RTX 4070 Ti Super）上运行 Qwen4-35B-A3B 3-bit 量化模型的完整过程：先以 llama.cpp 提供 65K 窗口推理，再换用 Strata 达到 262K 窗口，给出各窗口占用下的读写速度表、Mac 上的对照测试，以及接入 pi 与 Claude Code 两个 agent 的配置文件。附带三个由模型逐轮生成的 three.js 3D 场景、全部 prompt、评测脚本与轮次记录，面向想在自己硬件上复现的本地 LLM 用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 RUN.md：llama.cpp 与 Strata 两种引擎的文件、设置、命令与对比基准
- 记录 262K token 窗口下的实测速度表（写入 165-219 tok/s）
- 包含 pi 与 Claude Code 指向本地服务器的配置脚本（setup/）
- 三个模型生成的 three.js 场景及逐轮 prompt、评测与规则文件

## 适用场景

- 参考在 16GB 消费级显卡上运行 28.7GB 量化模型的参数设置
- 配置本地推理服务器作为 pi 或 Claude Code 的后端
- 复现用 LLM 逐轮迭代生成 3D 场景的评测流程

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: Notes, settings, scripts, speed tests and scenes from the Code Bear video about running Qwen 4 35B on an RTX 4070 Ti
> L7: **Want to run it yourself? Start with RUN.md:** the files, the settings for llama.cpp and Strata, the commands, and 
> L116: Qwen wrote every line of the scene code. Each scene is one HTML file with three.js loaded from a CDN, so you need 

## 星数曲线

```mermaid
xychart-beta
    title "realcodebear/qwen4-35b-rtx-4070-ti-super 星数(近 7 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 10
    line [3, 5, 6, 7, 8, 9, 9]
```

2026-12-13 3 → 2026-12-24 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `e701efc6fcb4` · [字段定义](../../DATASET.md)*
