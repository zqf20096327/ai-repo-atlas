# EnragedAntelope/comfyui-identity-forge

⭐ 31 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/EnragedAntelope/comfyui-identity-forge) · 个人维护

**ComfyUI 角色生成节点包：从下拉选项产出连贯可复现的角色提示词**

一组 ComfyUI 自定义节点，将下拉菜单选择转换为自然语言角色描述（prompt_text/prompt_json），供图像模型渲染。约束引擎自动避免特征冲突（如胡须配寸头），每个字段可随机/锁定/省略，结果由种子驱动可复现。包含人物、原型（knight/astronaut 等）、Cosplay（手写正装描述）、生物化角色等节点，以及转面/表情/服装/场景/年龄表等表单生成节点。克隆到 custom_nodes 即用，无 Python 依赖。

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

- 下拉选择生成自然语言角色提示词，约束引擎自动消解特征冲突
- 种子驱动可复现，字段可锁定/随机/省略
- Cosplay 角色带手写正装描述，包含跨性别适配与命名生物节点
- Turnaround/Expression/Outfit/Scene/Age 等表单节点与 Vault 预设保存

## 适用场景

- 不写提示词工程，直接生成完整角色描述供文生图模型渲染
- 批量生成同一角色的多角度/表情/服装/场景参考图
- 在节点内浏览和搜索各 IP 的 Cosplay 角色库并逐个排队渲染

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L96: |**Identity Forge**|Lockable dropdowns in collapsible groups + the constraint engine → `prompt_text` (prose), `prom
> L110: Clone into `custom_nodes` and restart ComfyUI (no Python dependencies):

## 星数曲线

```mermaid
xychart-beta
    title "EnragedAntelope/comfyui-identity-forge 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-04", "2026-12-09", "2026-12-21"]
    y-axis "stars" 28 --> 32
    line [29, 30, 31, 31]
```

2026-11-22 29 → 2026-12-21 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b1b4389823d6` · [字段定义](../../DATASET.md)*
