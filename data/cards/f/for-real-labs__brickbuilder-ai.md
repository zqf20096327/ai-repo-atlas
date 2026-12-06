# for-real-labs/brickbuilder-ai

⭐ 41 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/for-real-labs/brickbuilder-ai) · [官网](https://brickbuilder.ai) · 组织维护

**用 LLM 设计乐高模型并给出搭建指南的 Agent**

面向乐高爱好者的搭建 Agent：用户描述或上传参考图后，LLM 设计模型，系统校验结构后输出 3D 预览、搭建说明、零件清单和可下载的 LDraw 文件，并支持继续修改。提供 brickbuilder.ai 网页、ChatGPT 插件和本地部署（Node.js+Python）三种使用方式；可选接入自有零件库存。包含多个独立 agent（Pip、Astrology、Fable），本地运行需 OpenAI 或 Anthropic API key；README 同时给出各 agent 在同一任务下的成本与零件数对照表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从文字描述或参考图生成模型、搭建步骤、零件清单与 LDraw 文件
- 可基于用户自有零件库存进行搭建
- 三种 agent：Pip（主 agent）、Astrology（图生 LDraw）、Fable（写构建脚本并在沙箱中执行）
- 支持用户以 Python recipe 文件扩展构建规则，启动时自动发现

## 适用场景

- 描述想要的作品，获得带步骤的乐高搭建方案
- 根据一张照片生成对应的乐高模型
- 用自有零件库存找可搭的东西
- 为特定连接修复问题添加自定义 recipe

## 场景标签

 · 领域:创意/玩具设计

## 证据(README 行号)

> L5: **A LEGO® building agent.** Tell Pip what you want to build, or give it a reference image. BrickBuilder uses an LLM 
> L67: Each option is one of two methods on one model. **Thorough** is a single long conversation in which the model looks

## 星数曲线

```mermaid
xychart-beta
    title "for-real-labs/brickbuilder-ai 星数(近 8 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-12", "2026-11-14", "2026-11-20", "2026-12-02", "2026-12-05", "2026-12-06"]
    y-axis "stars" 28 --> 42
    line [29, 32, 33, 34, 36, 40, 41, 41]
```

2026-11-06 29 → 2026-12-06 41（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `fa23e3e184c4` · [字段定义](../../DATASET.md)*
