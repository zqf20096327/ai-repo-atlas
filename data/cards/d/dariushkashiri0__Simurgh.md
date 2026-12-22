# dariushkashiri0/Simurgh

⭐ 4 · C · MIT · 推送 2026-12-16 · [GitHub](https://github.com/dariushkashiri0/Simurgh) · [官网](https://lnkd.in/p/g6a2etsx) · 个人维护

**ESP32-S3 上的纸雕神鸟语音伴侣：语音问答并显示表情**

基于 ESP32-S3 的桌面语音伴侣硬件项目：INMP441 麦克风采集声音，音量超阈值即开始录音，WAV 上传至 DeepSeek 语音转文字，回复由 deepseek-flash LLM 以 JSON（心情+文本）生成，再经 DeepSeek 文字转语音由 MAX98357A 放大器播放，GC9A01 圆形屏幕以纸雕风格切换 6 种心情表情。README 给出完整硬件清单、接线表、Arduino IDE 构建步骤与延迟优化记录。限制：识别、LLM 与语音均在云端，仅支持英语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音转文字、LLM 对话与文字转语音全流程经 DeepSeek API 在云端完成
- 无按钮无唤醒词，音量阈值触发录音
- 表情以 RGB565 数组程序化绘制，仅存脸部区域以省内存
- 记录端到端延迟从 10.5s 优化至约 5.6s 的过程

## 适用场景

- DIY 一台可以语音对话的桌面摆件
- 学习 ESP32-S3 的 I2S 录音与播放开发
- 参考云端语音助手的延迟优化思路

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: Simurgh is a small desktop companion you can talk to. Speak near it, and it listens, thinks, changes its face and an
> L25: The device runs on the ESP32-S3. Speech recognition, the LLM and the voice run in the cloud through DeepSeek's API.
> L31: |ESP32-S3 DevKitC N16R8 (16 MB flash, 8 MB PSRAM)|Brain, Wi-Fi, audio buffers|

## 星数曲线

```mermaid
xychart-beta
    title "dariushkashiri0/Simurgh 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-22"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-18 4 → 2026-12-22 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `dfa2d2a23250` · [字段定义](../../DATASET.md)*
