# liangci-ai/MOSS-YXBOX

⭐ 24 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/liangci-ai/MOSS-YXBOX) · 个人维护 · 中文 README

**ComfyUI 中文画布排版节点：可视化拖框控制图像布局**

把 ComfyUI 官方「Create Bounding Boxes」与「MOSS-Image Layout Prompt」合并为单个中文节点，提供可视化画布编辑物体框/文字框/角色框（16px 网格吸附、滚轮缩放、右键平移）、逐行参数列表、调色板、最多 64 张背景图分层、四种画布尺寸来源。输出前置/后置提示词加编译后的布局 JSON，并可从 PNG 原图中读回工作流布局信息还原画布。安装方式为复制到 ComfyUI 的 custom_nodes 目录或 git clone，需重启 ComfyUI。要求 ComfyUI 版本自带 MOSS-Image 节点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单画布可视化绘制物体框/文字框/角色框，16px 点阵吸附与缩放平移
- 布局提示词导入/导出，兼容草稿、编译 JSON、纯描述文字与带代码块的 LLM 回答
- 从 PNG 原图读取内嵌工作流信息自动还原布局与画布尺寸
- 背景图最多 64 张，支持图层顺序、压暗与逐行参数锁

## 适用场景

- 在 ComfyUI 里可视化调整文生图的多物体布局
- 从已有出图 PNG 反推布局并微调重新生成
- 将手绘的框布局编译为 MOSS-Image 布局 JSON 提示词

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: 把 ComfyUI 官方的 **「Create Bounding Boxes」** 与 **「MOSS-Image Layout Prompt」** 合成 **一个** 中文节点，配一块能直接拖的布局画布：
> L29: Install: copy this folder to `ComfyUI/custom_nodes/MOSS_YXBOX`, restart ComfyUI, hard-refresh the browser. Requires

## 星数曲线

```mermaid
xychart-beta
    title "liangci-ai/MOSS-YXBOX 星数(近 11 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-29"]
    y-axis "stars" 15 --> 25
    line [16, 17, 18, 19, 18, 19, 20, 22, 23, 24, 24]
```

2026-11-30 16 → 2026-12-29 24（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d97cdb784b8d` · [字段定义](../../DATASET.md)*
