# felixbfx/MuleCreate

⭐ 129 · Python · GPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/felixbfx/MuleCreate) · 个人维护

**3D 线稿草图工具：把草图交给 AI 在 Houdini/Blender 中建模**

Mule Create 是独立的 3D 技术草图程序：在空间中放置平面并用线条绘制，线条可生成曲面、放体和曲线网；支持为绘制部位附加笔记、参考图片、视频与语音反馈。导出包含图片、笔记、USD 场景文件与工作规则的 Sketch Brief，AI 助手（如 Claude Code、Codex、Gemini）据其在 Houdini 或 Blender 中重建模型；程序运行期间还提供本地 MCP 服务器（127.0.0.1:8770）供 AI 直接查看场景。当前为 Alpha 状态，Windows 包经过测试，Linux 从源码运行，macOS 未测试；语音转写用本地 faster-whisper。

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

- 在平面/曲面/导入网格上绘制线条，可生成曲面、放体与曲线网
- 导出 Sketch Brief（图片+笔记+USD+规则）供 AI 重建模型
- 本地 MCP 服务器让 AI 在 Mule 运行时直接读取场景
- Review 功能录制语音/相机/指针并由 faster-whisper 本地转写为草稿笔记

## 适用场景

- 概念设计阶段先画 3D 线稿，再让 AI 生成 Houdini/Blender 模型
- 在草图上附加图文与语音评审意见，供 AI 理解需求
- 需要在 Houdini、Blender、OpenUSD 之间交接建模资产的流程

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L17: Mule Create (short: Mule) is a standalone program for technical sketching in 3D. You draw lines on planes that you
> L20: pictures, notes, a USD file of the scene and working rules, from which an AI (for example Claude Code or Codex)
> L21: rebuilds the object in Houdini or Blender. While Mule is open, the AI can also look at the scene directly through a
> L22: local MCP server.

## 星数曲线

```mermaid
xychart-beta
    title "felixbfx/MuleCreate 星数(近 22 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17"]
    y-axis "stars" 35 --> 137
    line [43, 56, 60, 65, 66, 68, 71, 72, 74, 75, 76, 77, 84, 98, 101, 105, 116, 122, 123, 125, 129, 129]
```

2026-11-19 43 → 2026-12-17 129（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `4132e3354214` · [字段定义](../../DATASET.md)*
