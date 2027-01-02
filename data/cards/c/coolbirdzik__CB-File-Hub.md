# coolbirdzik/CB-File-Hub

⭐ 23 · Dart · 推送 2027-01-01 · [GitHub](https://github.com/coolbirdzik/CB-File-Hub) · 组织维护

**跨平台文件管理器：搜索标签、网络存储、清理与 AI 视频翻译**

基于 Flutter 与 Rust 构建的标签页式文件管理应用，覆盖 Windows/macOS/Linux/Android。功能包括照片视频图库与层级标签、SSH/SFTP/SMB/FTP/WebDAV 网络访问、磁盘与应用存储清理、种子管理与云备份。AI 部分包括：本地实时视频字幕翻译（Whisper 语音识别 + 翻译模型，38 种目标语言，离线运行，可导出 SRT），以及 CB Agent 文件助手（自然语言搜索与管理文件，改动前先确认）。提供商店安装包与源码构建路径。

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

- 本地实时视频字幕翻译：Whisper 识别 100 种口语、翻译 38 种目标语言，离线可用并导出 SRT
- CB Agent 自然语言文件助手：支持 OpenAI/Anthropic/OpenRouter/Ollama/LM Studio 或本地 GGUF 模型，改动文件前先确认
- 磁盘清理与应用存储分析：区分可安全清理项，清理走回收站
- Rust 工作线程处理重负载操作，SSH 客户端支持隧道与多种主机导入格式

## 适用场景

- 在观看外文视频时生成本地双语字幕
- 用自然语言查找重复视频、大文件或给照片打标签
- 通过 SSH/SFTP 与 SMB/WebDAV 集中管理本地与远程文件
- 清理各应用缓存与残留数据、释放磁盘空间

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: **The all-in-one tool for your files and media.** CB File Hub is a tabbed file manager, a photo and video gallery an
> L67: ### CB Agent: AI file assistant
> L19: ## Real-time video translation on Android and desktop

## 星数曲线

```mermaid
xychart-beta
    title "coolbirdzik/CB-File-Hub 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-26", "2027-01-02"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-12-04 21 → 2027-01-02 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `d832e606e3be` · [字段定义](../../DATASET.md)*
