# SimpleAI2026/SimpleExcalidraw

⭐ 36 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/SimpleAI2026/SimpleExcalidraw) · [官网](https://excalidraw-phi-woad.vercel.app) · 个人维护 · 中文 README

**中文增强的 Excalidraw 画板：加 AI 画布对话与绘制动画**

Excalidraw 的定制 fork，在原画板基础上增加：中文手写字体回退栈、应用内多画布切换、SimpleChat AI 画布对话面板（通过 get_selection/get_scene_summary 工具读取画布上下文，insert_elements 安全追加元素）、以及基于 SVG 导出的绘制动画预览（5–90 秒时长、循环与播放控制）。AI 对话支持 OpenAI 兼容接口（SSE 流式）与 Chrome 内置 Gemini Nano 纯聊天，配置持久化于 localStorage，历史按画布隔离存于 IndexedDB。默认未记住 API Key 时密钥仅存内存。提供 Vercel 在线地址、本地 yarn 启动与 Docker Compose 方式。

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

- AI 画布对话通过三个画布工具读取选区/场景摘要并安全追加元素
- 默认模型 zai-org/GLM-5.3-Flash，可在设置中修改，支持 OpenAI 兼容 Base URL 与代理
- 绘制动画预览支持 5/10/15/30/60/90 秒时长、循环、暂停/继续、重播，无 WAAPI 时降级为静态 SVG
- 多画布切换、中文手写字体、聊天历史按画布隔离存 IndexedDB

## 适用场景

- 需要在白板中用对话方式让 AI 读取并修改当前图形
- 中文界面与中文手写风格的图表/示意图绘制
- 把画布图形导出为绘制过程的动画演示
- 本地或 Docker 自托管在线画板

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: SimpleExcalidraw 是 Excalidraw 的定制 fork：中文手写体、多画布、AI 画布对话（SimpleChat）与绘图动画预览。
> L14: - [x] AI 画布对话（SimpleChat）：通过工具读取当前选区与画布摘要（`get_selection` / `get_scene_summary`）、安全追加元素（`insert_elements`，自动重映射内部 I

## 星数曲线

```mermaid
xychart-beta
    title "SimpleAI2026/SimpleExcalidraw 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-12-04 36 → 2027-01-02 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `718513d40eca` · [字段定义](../../DATASET.md)*
