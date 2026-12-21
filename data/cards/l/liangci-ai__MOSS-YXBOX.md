# liangci-ai/MOSS-YXBOX

⭐ 20 · JavaScript · MIT · 推送 2026-11-27 · [GitHub](https://github.com/liangci-ai/MOSS-YXBOX) · 个人维护 · 中文 README

**ComfyUI 中文画布排版节点：拖框控制文生图布局**

把 ComfyUI 官方 Create Bounding Boxes 与 MOSS-Image Layout Prompt 合并为单个中文节点的自定义插件。提供可拖拽的布局画布（16 像素点阵吸附、缩放平移），物体/文字/角色框逐行列表编辑（类型、文字、宽高、颜色、坐标），最多 64 张背景图分层压暗，四种画布尺寸来源；支持从 PNG 原图中读回工作流里的布局提示词自动还原排版，导入/导出与官方节点逐字节一致。通过复制目录到 ComfyUI custom_nodes 或 git clone 安装，需重启 ComfyUI；文件夹名不能含空格，要求所装 ComfyUI 自带 MOSS-Image 节点。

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

- 单画布管理物体框/文字框/角色框，16 像素点阵吸附与逐行列表编辑
- 从 PNG 原图读取内嵌工作流信息，自动还原布局提示词
- 布局提示词导入/导出与官方节点逐字节一致，兼容草稿/编译 JSON/纯描述三种输入
- 最多 64 张背景图分层、压暗、独立图层控制

## 适用场景

- 文生图前用拖框方式精确控制物体与角色的位置布局
- 从已生成的 PNG 反推排版并在此基础上微调
- 与团队交换与官方格式一致的布局提示词

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: 把 ComfyUI 官方的 **「Create Bounding Boxes」** 与 **「MOSS-Image Layout Prompt」** 合成 **一个** 中文节点，配一块能直接拖的布局画布：
> L28: Install: copy this folder to `ComfyUI/custom_nodes/MOSS_YXBOX`, restart ComfyUI, hard-refresh the browser. Requires

## 星数曲线

```mermaid
xychart-beta
    title "liangci-ai/MOSS-YXBOX 星数(近 10 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 12 --> 21
    line [13, 15, 16, 17, 18, 19, 18, 19, 20, 20]
```

2026-11-22 13 → 2026-12-21 20（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2d37f52a743b` · [字段定义](../../DATASET.md)*
