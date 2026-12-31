# jeankassio/ComfyUI_MinimaxH3_Style_Selector

⭐ 3 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/jeankassio/ComfyUI_MinimaxH3_Style_Selector) · 个人维护 · 中文 README

**为 ComfyUI 提供 MiniMax H3 图像风格提示词选择器**

一个 ComfyUI 自定义节点：内置 600 个风格预设目录（继承 Krea2 Style Selector 的 397 个名称与 ID，新增摄影、动画、传统艺术与平面设计 203 个预设），通过下拉菜单、导航按钮或图库选取风格，输出 style_prompt 与 style_name，经文本拼接节点接入 MiniMax H3 Image Conditioning。图库支持搜索、排序、收藏与复制提示词；附带本地批量生成预览图的脚本，预览与目录均存于本地。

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

- 600 个风格预设目录，含 397 个继承名称与 ID
- 图库支持搜索、排序、收藏与复制提示词
- 附本地预览生成脚本（支持 --style、--workflow 参数，跳过已验证文件）
- 节点与图库改编自 Krea2 Style Selector（MIT 许可）

## 适用场景

- 在 ComfyUI 工作流中为 MiniMax H3 图像生成挑选风格预设
- 固定场景与种子对比不同风格的视觉差异
- 本地批量生成并维护风格预览图库

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L11: 1. Place this folder in `ComfyUI/custom_nodes` and restart ComfyUI.
> L14: 4. In **Concatenate Text**, put your scene description in `string_a` and connect `style_prompt` to `string_b`. End 

## 星数曲线

```mermaid
xychart-beta
    title "jeankassio/ComfyUI_MinimaxH3_Style_Selector 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `d0b22714b1e1` · [字段定义](../../DATASET.md)*
