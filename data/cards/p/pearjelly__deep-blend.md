# pearjelly/deep-blend

⭐ 102 · JavaScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/pearjelly/deep-blend) · [官网](https://github.com/pearjelly/deep-blend#quick-start) · 组织维护 · 中文 README

**在 DeepSeek Harness 内创建与精修 Blender 产品场景的插件**

以 DSH 插件形式提供 Blender 场景创建工作流：从产品配方或用户自有 glTF/GLB/OBJ 模型起步，编辑尺寸、材质、相机与灯光，真实渲染预览并保存不可变修订历史。SceneSpec 声明式文档为源头，.blend 为编译产物，支持场景重建；交付环节渲染 PNG 帧并编码 MP4，带取消、恢复与逐帧校验机制。工作台与 agent 两种预设，agent 提供 20 个工具。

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

- 可编辑配方（SceneSpec）为源头，.blend 为编译产物，场景可重建
- agent 预设提供 20 个模型可见工具，覆盖场景、资产、预览与交付
- 每次接受的修改生成不可变修订，支持版本恢复与历史保留
- 渲染交付带帧校验、断点恢复与审批门控

## 适用场景

- 从配方或自有模型创建产品渲染图与展示视频
- 通过对话让 agent 检查预览并做有边界的场景修改
- 对比修订版本并保留渲染出处信息

## 场景标签

 · 领域:3D/产品可视化工具

## 证据(README 行号)

> L9:  Your Blender studio, inside DeepSeek Harness.
> L127: |**Work with an agent**|Describe a scene, inspect previews and make bounded changes with the DeepBlend Studio pres
> L130: The agent preset provides **20 model-visible tools** for scenes, assets, complete fitted views, previews, visual r

## 星数曲线

```mermaid
xychart-beta
    title "pearjelly/deep-blend 星数(近 5 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-29"]
    y-axis "stars" 95 --> 103
    line [101, 102, 96, 102, 102]
```

2026-10-27 101 → 2026-11-29 102（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `706647b11576` · [字段定义](../../DATASET.md)*
