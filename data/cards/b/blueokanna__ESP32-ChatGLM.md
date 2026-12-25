# blueokanna/ESP32-ChatGLM

⭐ 34 · C++ · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/blueokanna/ESP32-ChatGLM) · 个人维护 · 中文 README

**把 ESP32-S3 变成网页聊天设备，经智谱 API 与 GLM 对话**

固件项目：在 ESP32-S3 上运行，自带 Web 界面（密码保护、明暗主题），用户通过浏览器与 GLM 模型对话，推理由智谱 BigModel API 完成，固件负责页面服务与对话上下文管理（默认流式、8 KiB 历史）。可选 MAX9814 麦克风经 glm-asr 转录实现语音输入，SNR9816VR_TTS 模块经 UART 做 GB2312 语音回放。默认模型 glm-5.3，支持 Streaming/Sync/Async 三种请求模式；需 Arduino IDE 2 或 arduino-cli 编译烧录，参考板为 YD-ESP32-S3-N16R8（16MB flash）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备自托管 Web 聊天界面，含密码保护与本地 API 路由
- 流式/同步/异步三种请求模式，最多保留 4 轮上下文
- 可选语音输入（MAX9814 + BigModel 转录）与 UART 语音回放（SNR9816VR_TTS）
- 支持 PEAP 企业 Wi-Fi 与 NVS 历史持久化

## 适用场景

- 在无屏幕的 ESP32 小设备上与 GLM 对话
- 局域网内通过手机或电脑浏览器访问硬件聊天终端
- 给 DIY 项目加语音问答能力

## 场景标签

`聊天机器人` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L5: ESP32 ChatGLM turns an ESP32-S3 into a local chat device for phones and computers. Open the device's web page to cha
> L12: The firmware defaults to **GLM-5.3** (`glm-5.3`) and streams replies. As of December 1, 2026, Zhipu lists GLM-5.4 f
> L26: You need an ESP32-S3 board, a USB data cable, a Wi-Fi network with Internet access and a BigModel standard API key.

## 星数曲线

```mermaid
xychart-beta
    title "blueokanna/ESP32-ChatGLM 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-14", "2026-12-25"]
    y-axis "stars" 30 --> 35
    line [31, 33, 34, 34]
```

2026-12-03 31 → 2026-12-25 34（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `707c19f16f9e` · [字段定义](../../DATASET.md)*
