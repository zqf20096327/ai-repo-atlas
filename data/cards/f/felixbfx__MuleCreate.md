# felixbfx/MuleCreate

⭐ 133 · Python · GPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/felixbfx/MuleCreate) · 个人维护

**3D 线稿草图工具：把草图交给 AI 在 Houdini/Blender 中建模**

面向技术草图与概念设计的独立 3D 程序：在空间中放置绘图平面并用线条勾画，线可生成曲面、放样与曲线网；支持附注、参考图、视频与语音反馈，语音转写通过本地 faster-whisper 完成。核心机制是导出 Sketch Brief（图片、笔记、USD 场景与工作规则），由外部 AI 助手（Claude Code、Codex、Gemini 等）据此在 Houdini 或 Blender 中重建对象；程序运行期间提供本机 MCP 服务器供 AI 直接读取场景。当前为 Alpha，Windows 包经过测试，Linux 从源码运行，macOS 未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 导出 Sketch Brief（图片/笔记/USD/工作规则）供 AI 重建模型
- 运行期间提供本机 MCP 服务器（127.0.0.1:8770），AI 可直接查看场景
- 审阅模式录制语音、相机与指针，由本地 faster-whisper 转写为草稿笔记
- 提供 Windows 免安装包与源码运行方式，界面支持英语和德语

## 适用场景

- 概念设计阶段画 3D 线稿草图并附注参考素材
- 把草图交给自己惯用的 AI 编码助手在 Houdini/Blender 中建模
- 审阅场景时用语音反馈生成结构化笔记

## 场景标签

 · 领域:3D 建模/概念设计

## 证据(README 行号)

> L17: Mule Create (short: Mule) is a standalone program for technical sketching in 3D. You draw lines on planes that you
> L20: pictures, notes, a USD file of the scene and working rules, from which an AI (for example Claude Code or Codex)
> L21: rebuilds the object in Houdini or Blender. While Mule is open, the AI can also look at the scene directly through a

## 星数曲线

```mermaid
xychart-beta
    title "felixbfx/MuleCreate 星数(近 22 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 49 --> 139
    line [56, 60, 65, 66, 68, 71, 72, 74, 75, 76, 77, 84, 98, 101, 105, 116, 122, 123, 125, 129, 132, 132]
```

2026-11-20 56 → 2026-12-19 132（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `25fddbcf0c3b` · [字段定义](../../DATASET.md)*
