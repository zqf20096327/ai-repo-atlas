# dengxuezhao/TypeFree

⭐ 144 · Kotlin · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/dengxuezhao/TypeFree) · [官网](https://typefree.xuezhao.space) · 个人维护 · 中文 README

**Android 本地优先双引擎输入法：Rime 打字加离线/BYOK AI 语音**

基于 Kotlin + Jetpack Compose + C++ librime 的 Android 输入法（Android 8.0+），GPL-3.0 开源，零中心服务器、零埋点。打字侧内置智能英文、雾凇全拼、九键 T9、6 种双拼并支持导入第三方 Rime 方案；AI 侧内置 8 款 sherpa-onnx 离线语音引擎与 llama.cpp 运行的本地 Qwen 0.8B 净写，也可填自有 API Key 直连多家服务商实现流式听写与帮写。离线推理运行于独立 :local_ai 进程。提供官方完整版与纯开源 foss-libre 两款安装包，Pro 功能一次买断；Windows/macOS 桌面端公测中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 双引擎打字：librime 1.17.0 + 智能英文，支持 .zip Rime 方案与 .dict.yaml 词库直装
- 8 款 sherpa-onnx 离线语音引擎 + llama.cpp 本地 Qwen 0.8B，断网可用
- BYOK 直连 Gemini Live / DeepSeek / 百炼 / 豆包 / OpenAI / 本地 Ollama
- 手机↔电脑 mTLS/BLE 零服务器协同与 WebDAV 加密同步

## 适用场景

- 在 Android 上使用 Rime 方案并自定主题与 2D 配列
- 无网络环境下离线语音听写与本地 AI 净写
- 用自己的 API Key 做低延迟流式语音输入
- 手机与电脑之间传剪贴板、无线麦克风与拍图 OCR

## 场景标签

`语音识别` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L7:  本地优先的原生双引擎输入法：高效打字（智能英文 + C++ librime）× 端侧离线 / BYOK AI 语音与写作
> L43: - **零 Key 端侧离线 AI + BYOK 极速语音**：内置 8 款 `sherpa-onnx` 离线语音引擎 + `llama.cpp` 本地 `Qwen 0.8B` 免费净写（断网可用、零 API 费）；也可填自有 A
> L90: - **纯开源版（`TypeFree-vX.Y.Z-foss-libre.apk`）**：100% 由本仓库 GPL-3.0 源码直接编译，不含任何闭源扩展或激活模块。

## 星数曲线

```mermaid
xychart-beta
    title "dengxuezhao/TypeFree 星数(近 25 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17"]
    y-axis "stars" 32 --> 154
    line [42, 46, 49, 54, 57, 59, 65, 68, 73, 80, 88, 93, 113, 118, 120, 123, 128, 133, 135, 140, 141, 143, 142, 144, 144]
```

2026-11-18 42 → 2026-12-17 144（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `67b15f27ab4b` · [字段定义](../../DATASET.md)*
