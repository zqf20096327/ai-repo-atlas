# EnragedAntelope/comfyui-identity-forge

⭐ 31 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/EnragedAntelope/comfyui-identity-forge) · 个人维护

**ComfyUI 角色提示词生成节点：下拉选择生成可复现角色描述**

一套 ComfyUI 自定义节点，把下拉菜单选择转换为自然语言角色描述文本与 JSON，供图像模型渲染。核心是约束引擎，自动避免年龄/发型/服装/光线等字段间的矛盾；每个字段可 Random（随机）、锁定或省略，种子驱动可复现。节点族包括人物生成、Archetype 主题预设、Cosplayer（手写版权校验服装描述的数百个角色）、Creature、修饰符、Vault 存取，以及 Turnaround/Expression/Outfit/Scene/Age Progression 等批量列表节点。安装无需 Python 依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约束引擎自动保证角色各字段描述不矛盾
- Cosplayer 节点内置数百个角色的手写版权服装描述，可在未见过该角色的 checkpoint 上渲染
- 种子驱动的可复现生成，Vault Save/Load 保存角色预设
- Turnaround/Expression Sheet 等节点一次队列输出同一角色的多视角/多表情/多服装提示词列表

## 适用场景

- 不用手写提示词工程就生成完整一致的角色图像
- 为同一角色批量生成多角度参考图
- 生成跨性别 cosplay 或非人类生物角色图像
- 把生成的角色保存为预设以便后续复用

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L110: Clone into `custom_nodes` and restart ComfyUI (no Python dependencies):
> L121: 1. Add **Identity Forge**, connect `prompt_text` → **CLIP Text Encode**.

## 星数曲线

```mermaid
xychart-beta
    title "EnragedAntelope/comfyui-identity-forge 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-12-04", "2026-12-09", "2026-12-11"]
    y-axis "stars" 28 --> 32
    line [29, 30, 31, 31]
```

2026-11-12 29 → 2026-12-11 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `c1a53e6d3bb4` · [字段定义](../../DATASET.md)*
