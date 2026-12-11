# getzipzi/zipzi-2d

⭐ 161 · Rust · GPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/getzipzi/zipzi-2d) · [官网](https://zipzi2d.com) · 组织维护 · 中文 README

**面向 AI Agent 协作的 2D 建模与动画桌面工具**

开源 2D 建模与动画工具，将可视化桌面编辑器与 Python API 连接：用户与 AI 编码 agent 可检视和编辑同一模型、共享撤销历史。支持 Live2D Cubism 参数化建模与 Spine 骨骼动画，含 PSD 导入、Cubism 项目导入导出、Spine JSON/二进制骨架导入。编辑器以 Rust 与 GPUI 构建，支持 macOS 与 Windows；SDK 为 MIT 许可并要求 CPython 3.14。目前处于早期开发，无稳定版本，API 与文件格式可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 桌面编辑器与 Python SDK 共享同一文档与撤销历史，AI agent 与用户可协同编辑
- 支持 Live2D Cubism 参数化建模与 Spine 骨骼动画两种工作流
- 提供 mesh 观察（导出高亮 wireframe 图像 + JSON 工作表）供图像型 agent 解读
- Python Runtime 支持脱离编辑器独立运行脚本做自动化

## 适用场景

- 让 AI 编码 agent 批量为 mesh 生成语义化命名并在编辑器中复核
- 导入 PSD 或既有 Live2D/Spine 模型继续建模与动画制作
- 用 Python 脚本在编辑器外做批量编辑自动化

## 场景标签

 · 领域:创意设计/2D 动画工具

## 证据(README 行号)

> L5: **An open-source 2D modeling and animation tool for creating alongside AI.**
> L7: You shape the artwork. Your AI agent helps with the modeling work. Zipzi connects
> L8: a visual desktop editor with a Python API, so you and your agent can inspect and
> L11: Zipzi 2D supports parameter-based modeling for Live2D Cubism and skeletal

## 星数曲线

```mermaid
xychart-beta
    title "getzipzi/zipzi-2d 星数(近 22 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 0 --> 176
    line [8, 9, 11, 12, 13, 15, 20, 25, 30, 33, 40, 52, 61, 68, 80, 86, 101, 112, 125, 137, 161, 161]
```

2026-11-12 8 → 2026-12-11 161（+153）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `ee14e56db57e` · [字段定义](../../DATASET.md)*
