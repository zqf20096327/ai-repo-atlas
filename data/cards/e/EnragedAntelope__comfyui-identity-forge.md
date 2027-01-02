# EnragedAntelope/comfyui-identity-forge

⭐ 33 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/EnragedAntelope/comfyui-identity-forge) · [官网](https://enragedantelope.github.io/comfyui-identity-forge/gallery/cosplay/) · 个人维护

**ComfyUI 角色描述生成节点：下拉选择即可产出可复现角色提示词**

一组 ComfyUI 自定义节点，将下拉选项转换为自然语言角色描述（prompt_text/prompt_json），供图像模型渲染。核心机制是约束引擎自动消除属性矛盾（如发型与胡须冲突），字段支持 Random/Lock/None 三态，seed 驱动可复现。节点涵盖随机人物、原型装扮、跨性别 cosplay（含手写考据的服装描述）与生物形态改造，另有 Turnaround/Expression/Outfit/Scene/Age Progression 等参考表生成节点，以及 Vault 存取预设。安装仅需克隆到 custom_nodes，无 Python 依赖；seed 复现仅在单一版本内有效。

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

- 约束引擎自动消除角色属性间的矛盾描述
- seed 驱动的可复现角色生成，支持锁定/随机/省略三态字段
- cosplay 角色带手写考据的服装描述文本，不依赖模型认识角色名
- 节点链式组合：Archetype→Cosplayer→Creature→Modifier 依次传递

## 适用场景

- 不写提示词直接生成连贯可复现的角色图像
- 批量生成同一角色的多角度参考图与表情表
- 给不同图像模型生成不冲突的角色描述文本

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L7: Identity Forge turns menu choices into clean, natural-language character descriptions that feed directly into your i
> L112: Clone into `custom_nodes` and restart ComfyUI (no Python dependencies):

## 星数曲线

```mermaid
xychart-beta
    title "EnragedAntelope/comfyui-identity-forge 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-25", "2026-12-28", "2027-01-02"]
    y-axis "stars" 28 --> 34
    line [29, 30, 31, 32, 33, 33]
```

2026-12-03 29 → 2027-01-02 33（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `551ca11921f9` · [字段定义](../../DATASET.md)*
