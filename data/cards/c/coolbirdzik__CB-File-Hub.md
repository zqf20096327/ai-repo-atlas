# coolbirdzik/CB-File-Hub

⭐ 22 · Dart · 推送 2026-12-18 · [GitHub](https://github.com/coolbirdzik/CB-File-Hub) · 个人维护

**跨平台一体化文件管理器：搜索标签、媒体管理、SSH/SMB 访问与本地视频实时翻译**

用 Flutter 与 Rust 构建的文件管理器，覆盖 Windows/macOS/Linux/Android，功能包括标签式文件浏览、照片视频库与无损剪辑、SSH/SFTP 客户端、SMB/FTP/WebDAV 网络共享访问、磁盘清理、应用存储分析、种子库（支持 qBittorrent/Transmission 导入）与 Google Drive/Dropbox/OneDrive 备份。AI 部分：本地 Whisper 转录加翻译模型实现播放中的实时双语字幕（38 种目标语言、100 种识别语言，本地离线处理）；CB Agent 文件助手支持自然语言查找、整理文件，操作前需确认，可接 OpenAI/Anthropic/OpenRouter/Ollama/LM Studio 或本地 GGUF 模型。提供商店安装包与源码构建路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地实时视频翻译字幕：Whisper 识别 100 种口语、翻译 38 种目标语言，离线处理不上云
- CB Agent 自然语言文件助手，移动/重命名/删除前先询问确认
- SSH 客户端（SFTP、隧道、多客户端配置导入）与 SMB/FTP/WebDAV 网络共享
- Rust 后台线程处理重负载：README 称 10 万文件全量重扫 84.9 ms

## 适用场景

- 在桌面播放外语视频时实时生成双语字幕
- 通过对话让 AI 助手查找重复视频、大文件并整理标签
- 一站式管理本地文件、SSH 服务器与网络共享
- 清理磁盘并分析各应用占用的缓存与数据

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: **The all-in-one tool for your files and media.** CB File Hub is a tabbed file manager, a photo and video gallery an
> L58: Ask in plain language: *"find duplicate videos"*, *"show large files from last year"*, *"tag these photos"*. The ag
> L130: |**Windows**|Microsoft Store, or the MSI installer / portable ZIP|

## 星数曲线

```mermaid
xychart-beta
    title "coolbirdzik/CB-File-Hub 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-12-16", "2026-12-22"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 22]
```

2026-11-23 20 → 2026-12-22 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `643ef4b06344` · [字段定义](../../DATASET.md)*
