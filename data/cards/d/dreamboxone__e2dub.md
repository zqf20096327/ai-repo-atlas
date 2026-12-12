# dreamboxone/e2dub

⭐ 10 · Python · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/dreamboxone/e2dub) · [官网](https://www.youtube.com/@Routekernel) · 个人维护 · 中文 README

**Enigma2 接收器插件：将直播电视实时翻译为波斯语/阿拉伯语配音或字幕**

运行在 DreamOS/Enigma2 的 ARM64 接收器（如 Dreambox One）上的插件，把当前播放频道的音频通过 WebSocket 直接发送至 Gemini Live Translation，接收翻译后替换或混入原声，并保留原频道画面。支持自动检测源语言、自动识别换台并重建翻译 pipeline、网络或服务中断自动重连、原声音量按键调节与翻译说话时自动压低原声。安装方式为 DEB/IPK 包，需自备 Gemini API Key，运行依赖 Enigma2、FFmpeg、Python 2.7 与 CA 证书。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 WebSocket 直连 Gemini 做直播频道实时配音，无中间服务器
- 自动检测换台并重建翻译 pipeline，断线自动重连
- 翻译语音与原声混音控制，翻译说话时自动压低原声
- 第二路 MPEG-TS UDP 输出，可在笔记本上用 VLC 同步观看

## 适用场景

- 在 Enigma2 卫星接收器上观看外语频道时实时听波斯语配音
- 在局域网内用 VLC 在笔记本上同步观看翻译后的电视画面
- 为不支持目标语言的直播频道生成翻译音频

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: E2Dub translates live TV audio into Persian or Arabic subtitles or dubbed audio on supported 4K Enigma2 receivers.
> L17: e2dub صدای شبکه در حال پخش را به Gemini می‌فرستد، ترجمه فارسی را دریافت
> L25: - مدل: `gemini-3.5-live-translate-preview`

## 星数曲线

```mermaid
xychart-beta
    title "dreamboxone/e2dub 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `e0a77ec87594` · [字段定义](../../DATASET.md)*
