# pearjelly/deep-blend

⭐ 96 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/pearjelly/deep-blend) · [官网](https://github.com/pearjelly/deep-blend#quick-start) · 组织维护 · 中文 README

**在 DeepSeek Harness 内创建与迭代 Blender 产品场景的插件**

以 DSH 插件形式提供的 Blender 工作台：从内置产品配方或导入的 glTF/GLB/OBJ 模型出发，编辑尺寸、材质、相机与灯光，每接受一次修改保存一个不可变场景修订；场景以 SceneSpec 为源真值，.blend 为编译产物，可从声明输入重建。提供工作台预设与 Agent 预设（21 个模型可见工具），渲染 PNG 帧并编码 MP4，交付记录可校验恢复。要求 Node.js、pnpm、DSH 与 Blender 就绪。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 预设提供 21 个模型可见工具，覆盖场景、预览、视觉评审与交付
- SceneSpec 为源真值、.blend 为编译产物，场景可重建
- 每次接受编辑生成不可变修订，支持版本恢复与历史保留
- 渲染帧逐帧校验，缺失或无效帧可续渲，支持取消与恢复

## 适用场景

- 用配方快速搭建产品渲染场景并保存可编辑 ZIP
- 通过对话让 Agent 描述并修改场景、对比渲染预览
- 导入自有 glTF/GLB/OBJ 模型生成图片与视频交付
- 用类型化公共 SDK 编写自定义配方或工具

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L9:  Your Blender studio, inside DeepSeek Harness.
> L137: |**Work with an agent**|Describe a scene, inspect previews and make bounded changes with the DeepBlend Studio pres

## 星数曲线

```mermaid
xychart-beta
    title "pearjelly/deep-blend 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 92 --> 106
    line [102, 103, 104, 105, 98, 99, 93, 94, 96, 96]
```

2026-12-02 102 → 2027-01-01 96（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0bba3328e935` · [字段定义](../../DATASET.md)*
