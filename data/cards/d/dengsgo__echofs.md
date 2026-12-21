# dengsgo/echofs

⭐ 38 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/dengsgo/echofs) · 个人维护 · 中文 README

**面向团队与个人的单二进制 HTTP 文件服务器：Web UI + WebDAV 挂载**

用 Rust 编写的轻量 HTTP 文件服务器，把任意目录变成带现代 Web UI 的小型站点：浏览器内预览图片/音视频、生成分享链接与二维码、在线管理文件（上传/重命名/删除/移动），同一目录通过可读写 WebDAV 挂载为 Finder/Explorer 网络盘。单二进制、零运行时依赖，跨 Linux/macOS/Windows 预编译发布；可选桌面 GUI（egui，构建时 --features gui）用于免命令行操作；提供 Basic Auth、路径穿越防护、上传限速与 JSON API。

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

- 单二进制零运行时依赖，Linux/macOS/Windows 预编译发布（含 dmg 安装包）
- 读写 WebDAV：挂载为网络盘，支持 PROPFIND/PUT/DELETE/MOVE 等 10 种方法
- Web UI 内置媒体预览、分享链接/二维码、文件夹 ZIP 流式下载与在线文件管理
- 可选 egui 桌面控制面板（构建时 --features gui），中英双语自动检测

## 适用场景

- 团队/朋友间通过链接或二维码分享文件
- 手机、平板、电脑之间互传和管理文件
- 当轻量 NAS 用，在电视大屏上播放电影
- 把目录挂载成本地网络盘直接读写

## 场景标签

 · 领域:文件服务/网络存储工具

## 证据(README 行号)

> L10: EchoFS is a lightweight HTTP file server written in Rust: it turns any directory into a tiny site with a modern web
> L18: - **Desktop GUI** *(optional)* — A native control panel (egui) to configure and run the server without the command 

## 星数曲线

```mermaid
xychart-beta
    title "dengsgo/echofs 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 31 --> 39
    line [33, 32, 33, 32, 33, 34, 35, 36, 37, 38, 38]
```

2026-11-22 33 → 2026-12-21 38（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `e424990e2173` · [字段定义](../../DATASET.md)*
