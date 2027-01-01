# nezirer/homeplot

⭐ 4 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/nezirer/homeplot) · 个人维护

**本地优先的 3D 家装设计工具，AI 代理代为建模改稿**

在浏览器中按真实尺寸设计自家住宅的开源工具：2D 平面图、3D 娃屋视图、第一人行走访、家具拖放与测量、路径追踪写实渲染、DXF 导入、设计变体对比与购物清单。AI 部分不内置于页面，而是通过本地文件与 HTTP API 由外部代理驱动：Claude Code、Codex、Gemini CLI 或任意 API 密钥/本地模型可从户型照片建项目、按笔记修改设计、生成精确尺寸的 GLB 家具模型，结果写入前经校验器检查。目前仅支持 macOS，界面为土耳其语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 真实尺寸建模：2D 平面、3D 娃屋与第一人称三种视图
- DXF 导入自动提取墙/门/窗，或从户型照片由 AI 建项目
- AI 通过本地文件与 HTTP API 驱动，支持 Claude Code/Codex/Gemini CLI 及 OpenAI 兼容 API、本地模型
- 本地服务器仅监听 127.0.0.1，无账号无云端

## 适用场景

- 按实际墙体尺寸重设计自己住的公寓
- 从 CAD 图纸或户型照片导入并生成 3D 模型
- 用 AI 代理根据笔记和家具照片自动生成精确尺寸 3D 模型
- 导出 SVG 平面图与购物清单做装修交底

## 场景标签

 · 领域:家居设计/建筑工具

## 证据(README 行号)

> L8: own furniture as exact-size 3D models) are done by an AI: **Claude Code, Codex or Gemini CLI on your subscription**,
> L95: Homeplot has no AI built into the page. Everything an AI does goes through plain files and a small local HTTP API, 
> L46: - **Your flat at real measurements**: walls with their real thickness, doors with their swing, windows, balcony

## 星数曲线

```mermaid
xychart-beta
    title "nezirer/homeplot 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-18 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `328ff1989db8` · [字段定义](../../DATASET.md)*
