# wuwangzhang1216/ora

⭐ 67 · Swift · MIT · 推送 2026-11-15 · [GitHub](https://github.com/wuwangzhang1216/ora) · [官网](https://main.d1cdtuylr567og.amplifyapp.com/) · 个人维护

**macOS 菜单栏实时语音翻译应用，本地端侧识别与翻译**

面向 macOS 的菜单栏应用：监听麦克风，用端侧 MLX 模型在 Metal GPU 上运行语音识别与翻译，将实时译文显示在悬浮字幕窗口。支持中/英/日/韩/法/德/西等多语种互译，提供 VAD 房间预设、质量档位、全局快捷键、双语/紧凑字幕布局与转录历史导出。可选 RealRouter 将音频或识别文本经 API 上传（密钥存 Keychain）。需 macOS 15+ 与 Apple Silicon；首次启动需下载模型并授权麦克风。另附 Python 参考 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 端侧 MLX 模型在 Metal GPU 上完成 VAD、识别与翻译，本地优先
- 字幕边说边更新，句内译文可随上下文修订
- Meeting 模式同时采集系统音频与麦克风，覆盖 Zoom 双方发言
- 可选 RealRouter 后端，API 密钥存于 Keychain

## 适用场景

- 跨语言会议或对话时查看实时双语字幕
- 为 Zoom 会议双方生成转录与翻译
- 离线环境下进行语音翻译，不上传数据

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L18: Ora listens to your microphone and streams live translations of what you say into a floating caption window, using 
> L20: - 🎙 **Native real-time**: on-device voice activity detection, speech recognition, and translation, all on the Metal
> L21: - 🔒 **Local by default**: offline recognition and translation after the one-time model download, no API keys or tel

## 星数曲线

```mermaid
xychart-beta
    title "wuwangzhang1216/ora 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-20", "2026-11-27", "2026-12-04", "2026-12-05"]
    y-axis "stars" 59 --> 68
    line [61, 60, 63, 64, 65, 66, 67, 67]
```

2026-11-02 61 → 2026-12-05 67（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6aa4ef01935a` · [字段定义](../../DATASET.md)*
