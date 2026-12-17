# Kronnartist/ComfyUI-EDGE-Monitor

⭐ 3 · JavaScript · 推送 2026-12-13 · [GitHub](https://github.com/Kronnartist/ComfyUI-EDGE-Monitor) · 个人维护

**在 Corsair 副屏上监控 ComfyUI 生成进度与 GPU 的仪表盘**

面向 Corsair XENEON EDGE（2560×720）副屏的 ComfyUI 监控面板，在浏览器或 iCUE iFrame 小部件中运行于与 ComfyUI 同机的 Windows PC。通过本地服务器读取 ComfyUI 的队列、历史、WebSocket 与进度数据，显示多阶段进度、ETA、吞吐曲线、会话计数与 GPU/显存读数，WebSocket 不可用时回退到本地滚动日志估算。提供 15 种触屏主题与模拟数据的免安装 demo。只读：不发送生成请求、不改动工作流，仅监听 IPv4 回环。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 ComfyUI 队列/历史/WebSocket 与内部进度数据，展示多阶段进度、ETA 与吞吐曲线
- 支持浏览器与 iCUE iFrame 小部件两种部署，含崩溃自动重启的静默启动方式
- 可选 GPU 面板经 nvidia-smi 读取第一块 NVIDIA GPU，RAM 与任务监控独立于 GPU 遥测
- 提供模拟读数的 demo.html，无需安装即可查看全部 15 种主题

## 适用场景

- 把 ComfyUI 生成进度投到 XENEON EDGE 副屏，主屏继续编辑工作流
- 用 iCUE 小部件在触控副屏上切换主题并查看任务状态
- 无 GPU 或离线时仍用模拟数据预览仪表盘界面

## 场景标签

 · 领域:AI 生成工作流的监控/桌面辅助工具

## 证据(README 行号)

> L3: Watch a ComfyUI generation from a second screen while keeping your workflow open on the main display. Designed for t
> L83: The dashboard listens on IPv4 loopback only. It reads ComfyUI queue, history, WebSocket and internal progress data 
> L89: This independent community project has no affiliation with Corsair, ComfyUI, or the owners of the theme references.

## 星数曲线

```mermaid
xychart-beta
    title "Kronnartist/ComfyUI-EDGE-Monitor 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-17"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-17 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `af50e98ef539` · [字段定义](../../DATASET.md)*
