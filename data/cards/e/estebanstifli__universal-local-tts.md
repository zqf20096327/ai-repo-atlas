# estebanstifli/universal-local-tts

⭐ 6 · C++ · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/estebanstifli/universal-local-tts) · 个人维护

**离线本地神经 TTS：任意应用中朗读选中文本并提供 OpenAI 兼容 API**

在本地运行神经语音合成模型（默认 Kokoro-82M，另有 Supertonic、KittenTTS、Phonon 等四个经过实测的模型，Tools > Models 可下载两百多个），覆盖热键朗读选中文本、语音克隆录音、命令行、OpenAI 兼容 REST API（127.0.0.1:7701 /v1/audio/speech）、C/C++ SDK 与 Windows SAPI 5 系统语音。原生 C++ 实现，无 Python 依赖；后台服务在空闲时卸载模型。Windows 提供签名安装包，Linux 需源码构建，macOS 磁盘镜像标记为 experimental，作者声明尚无真实桌面用户验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Ctrl+Alt+R 朗读任意应用中的选中文本，全程离线无遥测
- OpenAI 兼容本地 /v1/audio/speech API，现有 OpenAI 客户端改 base URL 即可用
- 200+ 可下载 TTS 模型，四个已实测，SHA-256 校验下载
- 10 秒录音语音克隆，支持 Vulkan/CUDA 图形卡选项

## 适用场景

- 为视障或阅读困难用户朗读任何程序里的文本
- 给本地脚本或应用提供无需云端的语音合成 API
- 把文本、剪贴板或文件转成 MP3/WAV 音频
- 用克隆的自己的声音生成朗读

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L55: Universal Local TTS runs neural text-to-speech (TTS) models such as Kokoro on your own computer
> L189: The service answers OpenAI's `POST /v1/audio/speech` on `http://127.0.0.1:7701`, so existing OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "estebanstifli/universal-local-tts 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `41b844fc2a1e` · [字段定义](../../DATASET.md)*
