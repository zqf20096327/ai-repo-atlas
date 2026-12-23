# dengsgo/echofs

⭐ 38 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/dengsgo/echofs) · 个人维护 · 中文 README

**Rust 单二进制 HTTP 文件服务器，提供 Web UI 与 WebDAV**

用 Rust 编写的轻量 HTTP 文件服务器，可将任意目录变为带 Web UI 的小型站点：浏览器内预览图片音视频、生成分享链接与二维码、直接管理文件（上传/重命名/删除/移动），并以读写 WebDAV 暴露同一目录，可在 Finder/Explorer/手机文件管理器中挂载为网络驱动器。单二进制、零运行时依赖，跨 Linux/macOS/Windows 提供预编译包；可选 GUI 面板需构建时启用 `--features gui`；含 Basic Auth、路径穿越防护、限速、访问日志与 JSON API。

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

- 单二进制、零运行时依赖，支持 Linux/macOS/Windows 预编译包
- 读写 WebDAV（PROPFIND/PUT/DELETE/MKCOL/COPY/MOVE 等）可挂载为网络驱动器
- Web UI 支持媒体预览、分享链接/二维码、文件管理与文件夹 ZIP 流式下载
- 可选 egui 桌面控制面板（构建时 opt-in），中英双语

## 适用场景

- 团队/朋友间通过链接或二维码共享文件
- PC、手机、平板之间互传文件
- 当轻量 NAS 用，在电视大屏上流式播放电影
- 把目录挂载为网络驱动器进行远程文件管理

## 场景标签

 · 领域:文件服务/网络存储

## 证据(README 行号)

> L10: EchoFS is a lightweight HTTP file server written in Rust: it turns any directory into a tiny site with a modern web
> L128: EchoFS ships an **optional** native desktop control panel (built with egui) for people who'd rather not use the co

## 星数曲线

```mermaid
xychart-beta
    title "dengsgo/echofs 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-23"]
    y-axis "stars" 31 --> 39
    line [33, 32, 33, 32, 33, 34, 35, 36, 37, 38, 38]
```

2026-11-24 33 → 2026-12-23 38（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `caa8ca0a815b` · [字段定义](../../DATASET.md)*
