# pearjelly/deep-blend

⭐ 93 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/pearjelly/deep-blend) · [官网](https://github.com/pearjelly/deep-blend#quick-start) · 组织维护 · 中文 README

**DSH 插件：在 DeepSeek Harness 内用 Blender 制作产品场景**

DeepBlend Studio 是一个 DSH（DeepSeek Harness）插件，将 Blender 工作台接入 agent 会话：可从内置配方或导入 glTF/GLB/OBJ 模型开始，编辑尺寸、材质、相机与灯光，每次修改生成不可变修订，比较真实渲染预览，最终交付 PNG 帧与 MP4 及可编辑 Blender ZIP。Agent 预设提供 21 个工具；工作台预设支持手动操作。需 Node.js、pnpm、DSH 与 Blender 环境；MP4 编码另需 FFmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 SceneSpec 为源的场景描述，.blend 为编译产物，可从声明输入重建
- 每次接受的修改生成不可变修订，支持恢复与历史保留
- Agent 预设提供 21 个模型可见工具，覆盖场景、资产、预览、审查与交付
- 交付阶段逐帧校验，支持取消、重试与断点续渲

## 适用场景

- 电商产品图：从配方或自有模型出发生成渲染图与视频
- 通过对话让 agent 修改场景并保存为可回溯的修订
- 导入 glTF/OBJ 模型后调整灯光材质并输出 1080p 动画
- 下载含已验证视频的可编辑 Blender 工程继续编辑

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L9:  Your Blender studio, inside DeepSeek Harness.
> L140: The agent preset provides **21 model-visible tools** for scenes, assets, complete fitted views, previews, visual r
> L28: With **Node.js 24.22.3 or newer**, **DSH 0.3.0-rc.2**, **pnpm 10.28.2** and **Blender 5.2.1** ready:

## 星数曲线

```mermaid
xychart-beta
    title "pearjelly/deep-blend 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-12-04", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-23"]
    y-axis "stars" 92 --> 106
    line [102, 103, 104, 105, 98, 99, 93, 93]
```

2026-11-24 102 → 2026-12-23 93（-9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `eff767d74316` · [字段定义](../../DATASET.md)*
