# pearjelly/deep-blend

⭐ 98 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/pearjelly/deep-blend) · [官网](https://github.com/pearjelly/deep-blend#quick-start) · 组织维护 · 中文 README

**给 DSH 用户的 Blender 产品场景创建与渲染插件**

运行在 DeepSeek Harness（DSH）内的插件，把 Blender 场景搭建搬进浏览器工作台：内置产品配方与自定义模型导入（glTF/GLB/OBJ），通过 SceneSpec 场景文档驱动真实 Cycles 渲染，每次接受的修改生成不可变版本（revision），支持预览对比、定机位审阅、PNG 帧渲染与 MP4 编码交付，失败可取消、重试与恢复。提供工作台与 Agent 两种预设，Agent 预设含 20 个工具；需 Node.js、pnpm、Blender 与 DSH 宿主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SceneSpec 为源真相，场景可从声明输入重建，.blend 为编译产物
- 每次接受的修改生成不可变 revision，支持恢复与历史保留
- Agent 预设提供 20 个模型可见工具（场景、资产、预览、审阅、交付）
- 渲染预算审批门与帧文件校验，渲染任务可取消/续跑

## 适用场景

- 为产品做可编辑的场景搭建并交付 PNG 图片与 MP4 视频
- 导入自己的 glTF/GLB/OBJ 模型后调整材质、灯光与相机
- 用 Agent 预设描述场景并由工具代为创建与修改
- 在浏览器中对比不同版本的渲染预览并保存参考图

## 场景标签

`Agent 框架` `图像生成` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L9:  Your Blender studio, inside DeepSeek Harness.
> L28: With **Node.js 22.23.3 or newer**, **DSH 0.1.5-rc.2**, **pnpm 10.28.2** and **Blender 5.2.1** ready:
> L126: |**Create in the workbench**|Use a recipe or import a model; edit dimensions, materials, cameras and lights|Workbe
> L127: |**Work with an agent**|Describe a scene, inspect previews and make bounded changes with the DeepBlend Studio pres

## 星数曲线

```mermaid
xychart-beta
    title "pearjelly/deep-blend 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-12-04", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 97 --> 106
    line [102, 103, 104, 105, 98, 98]
```

2026-11-18 102 → 2026-12-17 98（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ed31cc0a29f1` · [字段定义](../../DATASET.md)*
