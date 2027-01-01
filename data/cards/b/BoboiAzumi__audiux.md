# BoboiAzumi/audiux

⭐ 25 · TypeScript · 推送 2026-12-21 · [GitHub](https://github.com/BoboiAzumi/audiux) · [官网](https://audiux.azumi.ai.id) · 个人维护

**在浏览器本地分离人声与伴奏的 Web 应用**

单页 Web 应用，使用 HTDemucs 模型与 ONNX Runtime Web 在客户端完成音频的人声/音乐分离，文件不上传服务器。支持拖拽上传 MP3/WAV/FLAC/OGG/M4A，含波形播放器；解码（Web Audio API）、STFT/iSTFT（fft.js）与推理均在浏览器内运行，模型经 Web Worker 预加载。分离结果可同步播放并按曲目下载 WAV。需自行放置 htdemucs.onnx 模型文件，部署时需配置 COOP/COEP 头以启用 WASM 多线程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HTDemucs + ONNX Runtime Web 全程浏览器内推理，文件不发送到服务器
- 支持拖拽上传 MP3/WAV/FLAC/OGG/M4A 与波形播放器
- 分离结果双轨同步播放并可分别下载 WAV
- 模型经 Web Worker 预加载，UI 保持响应

## 适用场景

- 在浏览器里把歌曲拆成人声和伴奏
- 不想把音频上传到第三方服务的本地分离
- 提取伴奏用于翻唱或练习

## 场景标签

 · 领域:音频处理

## 证据(README 行号)

> L3: Aplikasi web SPA (Single Page Application) untuk memisahkan trek vokal dan musik dari file audio secara langsung di 
> L8: - **Proses di Browser**: Seluruh dekode sinyal (Web Audio API), STFT/iSTFT (`fft.js`), dan inferensi HTDemucs berjal

## 星数曲线

```mermaid
xychart-beta
    title "BoboiAzumi/audiux 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 12 --> 26
    line [13, 24, 25, 25]
```

2026-12-26 13 → 2027-01-01 25（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2d457a5e31de` · [字段定义](../../DATASET.md)*
