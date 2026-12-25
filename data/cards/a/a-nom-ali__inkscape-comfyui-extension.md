# a-nom-ali/inkscape-comfyui-extension

⭐ 38 · Python · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/a-nom-ali/inkscape-comfyui-extension) · 个人维护

**在 Inkscape 中调用 ComfyUI 生成图像的扩展插件**

一个 Inkscape 扩展，通过 HTTP 连接 ComfyUI API，让用户基于选中的 SVG 对象与提示词在 Inkscape 内直接生成 AI 图像。运行时扫描捆绑与用户工作流文件夹中的 API 格式工作流，自动分析节点图检测提示词、采样器控件与图像/遮罩/姿态输入，动态构建 GTK 对话框控件；支持 sidecar 清单覆盖默认值、批量输出与元数据嵌入。需要用户自行安装并运行 Inkscape（1.1+）与可访问的 ComfyUI 实例，扩展文件需手动复制到用户扩展目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行时发现 API 格式工作流并自动检测提示词/采样器/图像输入
- 捆绑 SDXL 文生图、图生图、修补、无缝图生图与 OpenPose ControlNet 工作流
- 生成图像嵌入元数据，可在 XML 编辑器中恢复设置
- 支持 sidecar 清单覆盖工作流名称、节点角色与默认参数

## 适用场景

- 在 Inkscape 设计稿中基于矢量对象直接生成 AI 图像
- 用自绘遮罩对图形做局部修补
- 用 OpenPose 骨架控制生成姿势一致的图像

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: The **Inkscape ComfyUI Extension** integrates Inkscape with the ComfyUI API, enabling users to generate images based
> L11: * **Dynamic workflow picker**: a GTK workflow dialog discovers API-format workflows at runtime and builds its contr
> L22: * ComfyUI API accessible at the configured URL (default: `http://127.0.0.1:8188/`).

## 星数曲线

```mermaid
xychart-beta
    title "a-nom-ali/inkscape-comfyui-extension 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-25"]
    y-axis "stars" 37 --> 39
    line [38, 38]
```

2026-12-20 38 → 2026-12-25 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `68226fb0b1cc` · [字段定义](../../DATASET.md)*
