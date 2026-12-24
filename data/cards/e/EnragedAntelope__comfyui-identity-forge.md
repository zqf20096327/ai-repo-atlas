# EnragedAntelope/comfyui-identity-forge

⭐ 32 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/EnragedAntelope/comfyui-identity-forge) · [官网](https://enragedantelope.github.io/comfyui-identity-forge/gallery/cosplay/) · 个人维护

**ComfyUI 角色提示词生成节点：下拉选属性生成一致可复现的角色描述**

一组 ComfyUI 自定义节点，通过可锁定/可随机的下拉选项构建角色的年龄、种族、面部、发型、身材、服装、姿势、光照等属性，由约束引擎消除互相矛盾的描述，输出自然语言提示词文本与 JSON，供图像模型渲染。包含随机人物、原型（骑士/宇航员等）、Cosplay（带手写服装描述的角色名录）、生物变形等节点，以及 Turnaround/Expression/Outfit/Scene/Age Progression 等参考表节点；种子驱动可复现，跨版本种子会漂移，可用 Vault 保存角色。安装需 clone 到 custom_nodes，无 Python 依赖。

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

- 下拉选择或随机生成角色属性，约束引擎自动处理属性冲突（如短发配胡须）
- Cosplay 节点为每个角色提供手写、核对原作的服装描述，可在不认识该角色的 checkpoint 上渲染
- 种子驱动的可复现生成；Vault Save/Load 保存并跨版本复用角色
- Turnaround/Expression/Outfit/Scene/Age Progression 节点从同一 prompt_json 生成多视角/表情/服装/场景/年龄列表

## 适用场景

- 不写提示词工程，通过菜单生成一致的角色图像描述
- 为虚构角色生成准确的 Cosplay 服装描述提示词
- 为同一角色批量生成多角度参考图或表情表
- 保存喜欢的角色并在后续工作流中复用

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L1: # ComfyUI Identity Forge
> L110: Clone into `custom_nodes` and restart ComfyUI (no Python dependencies):
> L121: 1. Add **Identity Forge**, connect `prompt_text` → **CLIP Text Encode**.

## 星数曲线

```mermaid
xychart-beta
    title "EnragedAntelope/comfyui-identity-forge 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-04", "2026-12-09", "2026-12-24"]
    y-axis "stars" 28 --> 32
    line [29, 30, 31, 31]
```

2026-11-25 29 → 2026-12-24 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `38d582862e11` · [字段定义](../../DATASET.md)*
