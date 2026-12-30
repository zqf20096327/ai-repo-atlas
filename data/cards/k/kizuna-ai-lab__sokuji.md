# kizuna-ai-lab/sokuji

⭐ 1,616 · TypeScript · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/kizuna-ai-lab/sokuji) · [官网](https://sokuji.kizuna.ai) · 组织维护 · 中文 README

**双语会议实时双向语音翻译应用：桌面端与浏览器扩展**

Kizuna AI Lab 开发的跨平台实时语音翻译工具，自动检测说话语言并在两个语言方向间实时互译。支持本地推理路径：ASR→翻译→TTS 全部在设备上运行（WASM/WebGPU），无需 API key、可完全离线；也可接入 OpenAI、Gemini、Palabra.ai、Soniox 等云服务商。桌面版提供 Windows/macOS/Linux 安装包，浏览器扩展可接入 Zoom、Meet、Teams 等网页会议平台，并支持虚拟麦克风路由与 AI 降噪。许可证为 AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动检测说话语言的双向实时翻译（Soniox two-way 模式，60+ 语言/3,600+ 语言对）
- 本地推理含 44 个 ASR、75 个翻译、137 个 TTS 模型，无需 API key 与网络
- 虚拟麦克风与系统音频捕获，翻译音频可路由到任意应用
- 30 种语言的本地化界面与 Simple/Advanced 双模式

## 适用场景

- 双语会议中让双方各自听到母语翻译
- 在 Zoom/Meet/Teams 网页会议中直接使用翻译字幕
- 无网络或注重隐私的场景下离线运行语音翻译
- 直播/录制时通过虚拟麦克风输出翻译语音

## 场景标签

`语音 Agent` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L25: Sokuji is a cross-platform live speech translation app for desktop and browser. It supports **Local Inference** — o
> L109: > Powered by Soniox two-way mode — 60+ languages, 3,600+ language pairs.

## 星数曲线

```mermaid
xychart-beta
    title "kizuna-ai-lab/sokuji 星数(近 25 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 1523 --> 1624
    line [1531, 1532, 1537, 1541, 1546, 1548, 1550, 1557, 1558, 1564, 1570, 1575, 1576, 1579, 1586, 1590, 1592, 1593, 1596, 1597, 1603, 1605, 1608, 1609, 1616]
```

2026-12-01 1,531 → 2026-12-30 1,616（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d361f2a1bd80` · [字段定义](../../DATASET.md)*
