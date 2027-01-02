# wuwangzhang1216/ora

⭐ 69 · Swift · MIT · 推送 2026-12-20 · [GitHub](https://github.com/wuwangzhang1216/ora) · [官网](https://main.d1cdtuylr567og.amplifyapp.com/) · 个人维护

**给 macOS 用户的菜单栏实时语音翻译应用**

Ora 是运行于 Apple Silicon Mac 的菜单栏应用，对会议、视频与对话提供实时双语字幕：可选麦克风、系统音频或二者混合输入，本地完成语音识别与翻译，模型下载后可离线运行，无需账号或 API key。可选开启 RealRouter 识别或 API 翻译等外部服务，API key 存入 Keychain，发送音频/文本前有确认提示。要求 macOS 15+ 与 Apple Silicon（M1-M4）。提供 dmg 安装包、Mac App Store 版本及 Python 参考命令行。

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

- 本地语音识别与翻译，模型下载后可离线运行
- Meeting 模式同时采集系统音频与麦克风并对齐时间轴
- 字幕布局支持双语、仅翻译、紧凑三种，历史可导出 TXT/SRT/JSON/Markdown
- 可选 RealRouter/API 外部后端，API key 存于 Keychain

## 适用场景

- 看外语视频或听外语对话时获取实时双语字幕
- Zoom 会议中同时为双方发言生成翻译字幕
- 不希望音频离开本机的隐私敏感场景

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L19: Ora is a menu bar app for Apple silicon Macs. Follow a video in another language, keep up with both sides of a call
> L23: - **Work offline.** Local speech recognition and translation run on your Mac after the models download. No account 

## 星数曲线

```mermaid
xychart-beta
    title "wuwangzhang1216/ora 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-25", "2026-12-26", "2027-01-02"]
    y-axis "stars" 65 --> 70
    line [66, 67, 68, 69, 69]
```

2026-12-03 66 → 2027-01-02 69（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `bfad49dfa871` · [字段定义](../../DATASET.md)*
