# Sincromisor/Sincromisor

⭐ 25 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Sincromisor/Sincromisor) · 组织维护

**自托管网页平台：3D 角色语音对话、配音直播与实时语音翻译**

在浏览器中加载 VRM 1.0 角色模型，提供三种模式：与 AI 角色对话（Parakeet 语音识别 + Gemma 会话模型 + 语音合成）、用户发言以角色声音朗读（シンクロ模式）、以及可选的实时语音翻译（ja2en/en2ja 等，基于 LIVoice-Simul-4B）。服务端以 Docker Compose 在 x86_64 Linux + NVIDIA GPU 上运行，支持局域网多端访问、多服务器分散部署、VictoriaLogs 日志检索、OBS 浏览器源接入和 CLI 方式调用语音识别/合成。全部组件可本地（on-premise）部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种模式：角色对话、角色配音（シンクロ）、实时语音翻译（ja2en/en2ja/ja2ja/en2en）
- VRM 1.0 角色模型可任意替换，浏览器缓存保存不上传服务器
- 语音识别支持专有名词词典校正，可上下文增强与候选重排序
- 翻译模型支持 int4 量化与空闲时 VRAM 卸载至主机内存

## 适用场景

- 搭建可完全本地部署的虚拟主播直播/配音环境
- 与 3D 角色进行语音对话
- 直播中实时中日语音翻译并同步口型与字幕
- 通过命令行使用语音识别与语音合成

## 场景标签

`语音 Agent` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L3: Webブラウザーで、かわいいキャラクターになっておしゃべりしたり、キャラクターと会話したりできます。
> L87: GPU音声認識にはDeNA版Parakeetを使用します（CPUのみでチャットを利用する場合は `.env` で `SINCRO_RECOGNIZER_LAYOUT=cpu-chat` を指定できます）。初回取得とオフラインでの準

## 星数曲线

```mermaid
xychart-beta
    title "Sincromisor/Sincromisor 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-24 25 → 2026-12-23 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1d8d87403f72` · [字段定义](../../DATASET.md)*
