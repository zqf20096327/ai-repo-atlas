# liangyuer/LuoDesk

⭐ 4 · Rust · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/liangyuer/LuoDesk) · 个人维护 · 中文 README

**把 Android 平板变成 Windows 电脑的 AI Agent 中枢与逐字歌词台**

Rust + Tauri 2 桌面端与 Android 原生/Web PWA 平板端组成的中枢软件：直连本机 codex app-server JSON-RPC 提供会话管理、流式展示与命令/文件权限审批；读取本机 Antigravity 会话并提供防递归只读守卫；通过 Windows SMTC 监听网易云音乐客户端，解析逐字/双语歌词并渲染到平板。Windows 提供便携 zip，Android 提供 APK，支持 USB ADB/蓝牙 PAN/Wi-Fi 连接与 6 位配对码授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直连 codex app-server JSON-RPC，提供流式 Markdown/Diff 展示与权限审批
- 读取 Antigravity 会话与 transcript.jsonl，内置防递归只读守卫
- 解析 LRC/逐字 YRC/双语歌词并本地 SQLite 缓存，60/120fps 渲染舞台
- USB ADB/USB 网络共享/蓝牙 PAN/Wi-Fi 四种连接方式与一次性配对码

## 适用场景

- 在平板上审批和查看本机 Codex Agent 会话与文件改动
- 把闲置平板做成网易云逐字歌词显示台
- 用 USB/蓝牙直连方式让平板控制桌面端服务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: LuoDesk 不是远程桌面镜像软件，而是基于真实数据接口与双向强类型事件流的独立智能控制中心：将 13.2 英寸等 Android 横屏平板变成 Windows 11 电脑的桌搭级 AI Agent 交互中枢与沉浸式网易云音乐逐字
> L13: 1. **真实 Codex 双向交互与审批（`luodesk-codex`）**
> L29: 6. **Windows 11 Tauri 2 桌面管理端（`apps/desktop`）**

## 星数曲线

```mermaid
xychart-beta
    title "liangyuer/LuoDesk 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-20"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2026-12-20 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `e1e268ce544e` · [字段定义](../../DATASET.md)*
