# EnragedAntelope/comfyui-identity-forge

⭐ 32 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/EnragedAntelope/comfyui-identity-forge) · [官网](https://enragedantelope.github.io/comfyui-identity-forge/gallery/cosplay/) · 个人维护

**为 ComfyUI 用户从下拉菜单生成连贯可复现角色提示词**

一组 ComfyUI 自定义节点：通过可锁定/随机化的下拉选项（人口属性、面部、发型、体型、服装、情绪等）生成自然语言角色描述，输出 prompt_text/prompt_json 供图像模型渲染，内置约束引擎避免特征矛盾，seed 驱动可复现。包含 Cosplayer（带手写角色服装描述）、Creature、Archetype、Turnaround/Expression/Outfit/Scene/Age Progression 参考图生成、Vault 存取等节点，可经 upstream 输入链式组合。安装仅需 git clone 到 custom_nodes 并重启，无 Python 依赖；seed 跨版本可能漂移，需 Vault 保存固定角色。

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

- 约束引擎自动避免特征冲突，输出自然语言提示词
- Cosplayer 节点携带手写、经校对的角色服装描述
- Turnaround/Expression/Outfit 等 sheet 节点一次队列生成同角色的多视角/表情/服装
- 节点经 upstream 输入链式组合，冲突时以最靠近 Identity Forge 的节点为准

## 适用场景

- 不写提示词工程就生成连贯一致的角色图像
- 生成指定动漫/游戏/影视角色的 cosplay 图像
- 为同一角色批量生成转面、表情、换装参考图

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L98: |**Identity Forge**|Lockable dropdowns in collapsible groups + the constraint engine → `prompt_text` (prose), `prom
> L112: Clone into `custom_nodes` and restart ComfyUI (no Python dependencies):

## 星数曲线

```mermaid
xychart-beta
    title "EnragedAntelope/comfyui-identity-forge 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-09", "2026-12-25", "2026-12-26"]
    y-axis "stars" 28 --> 33
    line [29, 30, 31, 32, 32]
```

2026-11-27 29 → 2026-12-26 32（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1aca59cff45f` · [字段定义](../../DATASET.md)*
