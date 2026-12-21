# sinhsac/android-camera-mcp

⭐ 3 · Kotlin · MIT · 推送 2026-12-06 · [GitHub](https://github.com/sinhsac/android-camera-mcp) · [官网](https://sinhsac.github.io/android-camera-mcp/) · 个人维护

**把 Android 手机变为 AI agent 的局域网远程相机（MCP）**

由三部分组成：Android 10+ 手机上的 Kotlin/CameraX 前台服务采集代理、Python asyncio 网关守护进程（:8765 设备端 / :8766 本地 API）、以及通过 FastMCP 暴露 15 个工具的 MCP 服务器。多模态 AI 客户端（Claude Desktop/Cursor/Kiro/Antigravity）由此获得快照、预览、低帧率流、手机端 ROI 裁剪、ML Kit 离线 OCR/条码识别与变焦/对焦/闪光灯等硬件控制。所有数据留在局域网，无云中转；需 Python 3.10+，相机权限与前台服务持续运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FastMCP 暴露 15 个工具：发现、分析、捕获、流、硬件控制五类
- ML Kit 在手机端离线完成 OCR/条码识别与曝光/对焦提示
- 手机端 ROI 裁剪与智能降分辨率，避免传输全尺寸图像
- mDNS 发现、心跳重连、命令队列与超时看门狗等容错机制

## 适用场景

- 让编码 agent 拍下 PCB/焊接点/万用表读数再分析
- 把白板或手写笔记拍照直接送入 AI 上下文
- 3D 打印与实验室环境的按需高清抓拍
- 给本地机器人或 agent 复用旧手机作光学传感器

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L12: **Turn any Android phone into a private, LAN-first remote camera for AI agents via the Model Context Protocol (MCP)
> L14: Android Camera MCP connects a **Kotlin / CameraX Android foreground service agent** to a decoupled **Python asyncio
> L134: The MCP server exposes **15 tools** via `FastMCP`:

## 星数曲线

```mermaid
xychart-beta
    title "sinhsac/android-camera-mcp 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `a9445f990ff8` · [字段定义](../../DATASET.md)*
