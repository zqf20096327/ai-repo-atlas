# EnragedAntelope/comfyui-identity-forge

⭐ 33 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/EnragedAntelope/comfyui-identity-forge) · [官网](https://enragedantelope.github.io/comfyui-identity-forge/gallery/cosplay/) · 个人维护

**ComfyUI 角色设定节点：下拉选择生成可复现的角色提示词**

作为 ComfyUI 自定义节点包，将下拉框选择转换为自然语言角色描述文本与 JSON，供图像模型渲染使用。字段可为 Random（随机）、锁定值或 None（省略），由约束引擎避免特征冲突；seed 驱动保证可复现。节点含人物、Archetype、Cosplayer（含手写服装描述）、Creature、Modifier、Vault 存取、Turnaround/表情/服装/场景/年龄表等，可通过 upstream 输入串联。安装为克隆到 custom_nodes 目录，无 Python 依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 下拉选择 + 约束引擎生成连贯、seed 可复现的角色提示词文本与 JSON
- Cosplayer 节点携带手写、经核对的服装描述，支持跨性别改编
- Turnaround/Expression/Outfit/Scene/Age Progression 等参考表节点输出同角色多视角/表情/服装列表
- Vault 保存/加载角色预设，节点可经 upstream 输入串联

## 适用场景

- 不写提示词工程即可生成连贯角色描述并批量渲染
- 为未见过的角色生成服装细节描述供任意图像模型渲染
- 为同一角色一次性生成多角度/多表情参考图
- 保存喜欢的角色为预设并在后续工作流中复用

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L7: Identity Forge turns menu choices into clean, natural-language character descriptions that feed directly into your i
> L98: |**Identity Forge**|Lockable dropdowns in collapsible groups + the constraint engine → `prompt_text` (prose), `prom
> L112: Clone into `custom_nodes` and restart ComfyUI (no Python dependencies):

## 星数曲线

```mermaid
xychart-beta
    title "EnragedAntelope/comfyui-identity-forge 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-09", "2026-12-25", "2026-12-28", "2026-12-29"]
    y-axis "stars" 28 --> 34
    line [29, 30, 31, 32, 33, 33]
```

2026-11-30 29 → 2026-12-29 33（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `d2a172adc31f` · [字段定义](../../DATASET.md)*
