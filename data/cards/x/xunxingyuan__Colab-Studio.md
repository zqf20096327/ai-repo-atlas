# xunxingyuan/Colab-Studio

⭐ 7 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/xunxingyuan/Colab-Studio) · 个人维护 · 中文 README

**管理 Colab GPU 算力的 AI 视频生成工作台控制台**

本地轻量控制面连接 Google Colab GPU 算力，用于运行 ComfyUI/Wan2.1/MiniMax-H3 的视频生成。核心机制包括云端独立看门狗进程（监测任务心跳与 nvidia-smi GPU 利用率，超时自动 unassign 停止计费）、网页实例一键接管、OpenSSH over WebSocket 端口映射与 5 秒断线自动重连、批量 ComfyUI 工作流队列、基于 Pillow+FFmpeg 的中文字幕硬烧录。凭据经系统 Keyring 加密存储，提供 --mock 零计费沙盒模式。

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

- 云端看门狗独立进程监测心跳与 GPU 利用率，超时自动关机停止计费
- SSH over WebSocket 端口映射与每 5 秒断线自动重连
- 批量 ComfyUI 工作流队列，支持 Wan2.1-T2V-1.3B 模板与自定义 API JSON
- 中文字幕硬烧录引擎自动探测系统 CJK 字体，不依赖 libass

## 适用场景

- 用 Colab 免费/低配 GPU 跑 ComfyUI 视频生成并防止忘关机扣费
- 批量提交分镜脚本自动出片、拼接并压制中文字幕
- 接管网页端已开启的 Colab GPU 实例统一管理

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: > **本地轻量控制面 + 云端 Colab GPU 算力**：专为 AI 视频生成（ComfyUI / Wan2.1 / MiniMax-H3）打造的跨平台自研控制台，内置防烧钱看门狗、网页实例一键接管、SSH 断线自动重连、批量
> L22:  - **云端独立看门狗（`backend/vm_assets/watchdog.py`）**：零第三方依赖，运行在 Colab VM 独立进程组，同时监测任务心跳与 `nvidia-smi` GPU 利用率；即使本机断网或合盖，
> L27: - **批量 ComfyUI 视频工作流队列**

## 星数曲线

```mermaid
xychart-beta
    title "xunxingyuan/Colab-Studio 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-18", "2026-12-20"]
    y-axis "stars" 2 --> 8
    line [3, 5, 6, 7, 7]
```

2026-12-03 3 → 2026-12-20 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `5dfc663f82ab` · [字段定义](../../DATASET.md)*
