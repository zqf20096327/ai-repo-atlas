# SimpleAI2026/SimpleExcalidraw

⭐ 36 · TypeScript · MIT · 推送 2026-11-05 · [GitHub](https://github.com/SimpleAI2026/SimpleExcalidraw) · [官网](https://excalidraw-phi-woad.vercel.app) · 个人维护 · 中文 README

**面向中文用户的 Excalidraw 定制版，加 AI 生成与动画回放**

基于 Excalidraw 的定制 fork，在原白板绘图之上增加：中文手写字体回退栈、多画布管理、AI 生成图形（替换/插入/新建画布，支持上传 PDF/md/txt/csv 作为 Prompt）、Mermaid 转图、右侧 SimpleChat 聊天面板（工具调用读写画布）以及基于 SVG+ WAAPI 的笔迹动画回放。Web 应用，本地以 Node/Yarn 启动或 Docker Compose 运行；实时协作需自行部署 excalidraw-room。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 生成图形：替换/插入/新建画布，可上传 PDF/md/txt/csv 作 Prompt
- SimpleChat 聊天面板提供 get_selection/insert_elements 等画布工具调用
- Mermaid → Excalidraw 转换
- SVG + WAAPI 的绘图笔迹动画回放（播放/暂停/取消/循环）

## 适用场景

- 在中文环境下使用白板绘图并多画布管理
- 把文档或 Mermaid 代码转成图表画布
- 录讲/演示时回放绘图笔迹过程

## 场景标签

`聊天机器人` `文档解析` · 领域:对话与助手

## 证据(README 行号)

> L4: SimpleExcalidraw 是 Excalidraw 的定制 fork：中文手写体、多画布、AI 生成、Mermaid 转换、绘图动画回放。
> L15: - [x] AI 生成（替换 / 插入 / 新建画布；可取消；PDF/md/txt/csv 灌入 Prompt）

## 星数曲线

```mermaid
xychart-beta
    title "SimpleAI2026/SimpleExcalidraw 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-11-11 36 → 2026-12-10 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `0a5b9df8f061` · [字段定义](../../DATASET.md)*
