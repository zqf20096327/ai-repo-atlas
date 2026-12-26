# getzipzi/zipzi-2d

⭐ 290 · Rust · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/getzipzi/zipzi-2d) · [官网](https://zipzi2d.com) · 个人维护 · 中文 README

**与 AI Agent 协作的 Live2D/Spine 类 2D 建模与动画桌面工具**

开源 2D 建模与动画工具，连接可视化桌面编辑器（Rust + GPUI 构建）与 Python SDK，用户与 AI 编码 Agent 可对同一模型进行检查、编辑并共享撤销历史。支持 Live2D Cubism 参数化建模与 Spine 骨骼动画，含网格、参数、变形器、BlendShapes 等工作项与 PSD 导入、Cubism/Spine 项目导入导出。编辑器支持 macOS 与 Windows，处于早期开发阶段，API 与文件格式可能变更。Python SDK 为 MIT 许可，编辑器为 GPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 可视化编辑器与 Python SDK 编辑同一模型并共享撤销历史
- 支持 Live2D Cubism 参数化建模与 Spine 骨骼动画工作流
- AI Agent 可通过 SDK 直接观察网格渲染图并批量编辑
- 提供 zipzi.local() 本地 Runtime 与编辑器连接两种运行模式

## 适用场景

- 让 AI 编码 Agent 批量为模型网格生成有语义的命名
- 制作 Live2D Cubism / Spine 格式的 2D 角色模型与动画
- 用 Python 脚本在编辑器外自动化批量建模任务

## 场景标签

 · 领域:设计/创作工具

## 证据(README 行号)

> L5: **An open-source 2D modeling and animation tool for creating alongside AI.**
> L7: You shape the artwork. Your AI agent helps with the modeling work. Zipzi connects
> L11: Zipzi 2D supports parameter-based modeling for Live2D Cubism and skeletal

## 星数曲线

```mermaid
xychart-beta
    title "getzipzi/zipzi-2d 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 8 --> 315
    line [33, 40, 52, 61, 68, 80, 86, 101, 112, 125, 137, 161, 202, 219, 224, 233, 244, 248, 256, 261, 265, 267, 270, 276, 283, 284, 290]
```

2026-11-27 33 → 2026-12-26 290（+257）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `af857e058030` · [字段定义](../../DATASET.md)*
