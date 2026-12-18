# dengsgo/echofs

⭐ 36 · Rust · Apache-2.0 · 推送 2026-11-21 · [GitHub](https://github.com/dengsgo/echofs) · 个人维护 · 中文 README

**单二进制 Rust HTTP 文件服务器：目录秒变带 Web UI 的站点**

以 Rust 编写的轻量 HTTP 文件服务器，将任意目录变成带 Web UI 的小型站点：浏览器内预览图片/音视频、链接与二维码分享、上传/重命名/删除/移动等文件管理，并以读写 WebDAV 暴露同一目录，可挂载为 Finder/Explorer 网络盘。单二进制、零运行时依赖，支持 Basic Auth、HTTP Range、文件夹 ZIP 流式下载、限速与路径穿越防护；另提供构建期可选的 egui 桌面控制面板（英文/简体中文双语）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制零运行时依赖，覆盖 Linux/macOS/Windows 预编译包
- 读写 WebDAV 挂载为网络盘（PROPFIND/PUT/MOVE 等 10 种方法）
- 浏览器文件管理与媒体预览、二维码/链接分享
- 可选 egui 桌面控制面板，构建期 --features gui 启用

## 适用场景

- 团队/朋友间跨设备共享文件，PC 与手机互传
- 作为轻量 NAS 在大屏上管理与串流影片
- 在 Finder/Explorer 中把远程目录挂载为网络盘进行读写

## 场景标签

 · 领域:文件共享/自托管服务

## 证据(README 行号)

> L10: EchoFS is a lightweight HTTP file server written in Rust: it turns any directory into a tiny site with a modern web
> L14: - **Single Binary** — Tiny footprint, zero runtime dependencies, blazing-fast startup

## 星数曲线

```mermaid
xychart-beta
    title "dengsgo/echofs 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18"]
    y-axis "stars" 31 --> 37
    line [33, 32, 33, 32, 33, 34, 35, 36, 36]
```

2026-11-19 33 → 2026-12-18 36（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 low · 依据 README sha `94a696c89120` · [字段定义](../../DATASET.md)*
