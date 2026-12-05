# pearjelly/deep-blend

⭐ 103 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/pearjelly/deep-blend) · [官网](https://github.com/pearjelly/deep-blend#quick-start) · 组织维护 · 中文 README

**DSH 插件：在 DeepSeek Harness 内创建并迭代 Blender 产品场景**

运行于 DSH（DeepSeek Harness）的 Blender 场景工作室插件：从产品配方（recipe）或用户自有 glTF/GLB/OBJ 模型起步，编辑尺寸、材质、相机与灯光，以 SceneSpec 声明式文档为源头、.blend 为编译产物，每次接受的修改生成不可变修订（revision）。支持真实渲染预览对比、PNG 帧渲染与 MP4 编码交付、可恢复的渲染任务与 ZIP 存档下载。提供工作台（手动）、Agent（20 个工具）与公共 SDK 三种使用方式；MP4 编码需另行安装 FFmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种工作方式：手动工作台、带 20 个工具的 Agent 预设、类型化公共 SDK
- SceneSpec 为源头，场景可从声明输入重建；修订历史不可变
- 渲染帧校验与断点续渲；交付记录保留渲染设置与来源
- 预构建 bundle 与源码两条安装路径，中英双语文档

## 适用场景

- 用配方或自有模型搭产品场景并出真实渲染图
- 通过对话让 agent 做有界修改并对比预览
- 渲染 PNG 帧并编码 MP4 交付视频
- 为场景创作编写可校验的自有配方或工具

## 场景标签

 · 领域:3D 建模/产品可视化

## 证据(README 行号)

> L9:  Your Blender studio, inside DeepSeek Harness.
> L126: |**Create in the workbench**|Use a recipe or import a model; edit dimensions, materials, cameras and lights|Workbe
> L127: |**Work with an agent**|Describe a scene, inspect previews and make bounded changes with the DeepBlend Studio pres

## 星数曲线

```mermaid
xychart-beta
    title "pearjelly/deep-blend 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-12-04", "2026-12-05"]
    y-axis "stars" 95 --> 104
    line [102, 96, 102, 103, 103]
```

2026-11-02 102 → 2026-12-05 103（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `562115945d23` · [字段定义](../../DATASET.md)*
