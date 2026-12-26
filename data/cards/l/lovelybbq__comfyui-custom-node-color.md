# lovelybbq/comfyui-custom-node-color

⭐ 33 · JavaScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/lovelybbq/comfyui-custom-node-color) · 个人维护

**ComfyUI 节点颜色选择器插件：可视化改节点背景色**

面向 ComfyUI 的前端自定义节点扩展，提供与 ComfyUI 原生菜单风格一致的颜色选择器。选中节点或分组后按 C 键打开，可通过色相/饱和度面板、HEX/RGB 输入或屏幕取色器修改节点背景色，支持批量选择、最多 39 个收藏色、描边/着色/侧条三种效果、可另存为预设并设为新节点默认外观。颜色与效果随工作流保存，支持 Ctrl+Z 整段撤销。需 ComfyUI 0.48+ 且仅支持 Nodes 2.0 画布；取色器仅在 Chromium 系浏览器且 HTTPS/localhost 下可用。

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

- 按 C 键为节点/分组批量改色，支持屏幕取色器与 HEX/RGB 输入
- 描边、着色控件、侧条三种效果，均取自节点自身颜色
- 预设系统：保存节点整体外观并设为新节点默认
- 文本颜色按背景自动切换，对比度至少 4.5:1

## 适用场景

- 给文生图工作流的不同分组（模型、提示词、采样、输出）标不同颜色
- 把自己常用的节点外观保存为预设套用到其他节点
- 让浅色节点的标签文字保持可读

## 场景标签

 · 领域:AI绘图工作流工具/UI扩展

## 证据(README 行号)

> L5: **A color picker for ComfyUI nodes and groups that looks like it shipped with ComfyUI.**
> L132: - Built for **Nodes 2.0**. The classic (LiteGraph) canvas is no longer supported.

## 星数曲线

```mermaid
xychart-beta
    title "lovelybbq/comfyui-custom-node-color 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-25", "2026-12-26"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-11-27 32 → 2026-12-26 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e62f7024078a` · [字段定义](../../DATASET.md)*
