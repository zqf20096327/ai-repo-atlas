# Taocrypt/MicMask

⭐ 216 · Kotlin · GPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/Taocrypt/MicMask) · [官网](https://micmask.taocrypt.com) · 个人维护 · 中文 README

**安卓本地实时 AI 变声：免 Root 注入麦克风，直接用于 QQ/微信/游戏**

安卓端实时变声应用：基于 RVC 音色转换，用 ONNX Runtime 在手机 CPU 上推理，通过 Shizuku 以 shell 身份注入麦克风，变声后的声音直接送入 QQ、微信、游戏等应用的录音通道，无需 Root 或虚拟机。端到端延迟约 300ms（骁龙 8 Gen 3 实测），另有 0.5 秒省电档与自动测速选档。2.1 测试版起支持骁龙 NPU（QNN HTP）加速声码器与 HuBERT。不附带音色模型，需自行导入 RVC .pth/.index 或从自配仓库下载。仅支持 arm64-v8a，Android 8.0+，注入模式需 Android 10+ 与 Shizuku。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 RVC 实时推理，录音不上传，无需 Root（Shizuku 注入）
- 骁龙 NPU 加速可选（声码器 ORT/NEON fp16/NPU，HuBERT 可上 NPU）
- 一键性能测试自动选择最快后端与线程数，跟不上自动降档
- 兼容 RVC .pth+.index 与 w-okada 导出的 ONNX，另有 GPT-SoVITS 本地 TTS

## 适用场景

- 语音聊天和游戏开黑时改变自己的音色
- 导入自己训练的 RVC 音色模型在手机上实时使用
- 对整段音频文件做高质量变声转换

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L13: MicMask 在手机本地把你的声音实时转换成另一个音色，并直接送进 QQ、微信、游戏等应用的麦克风。对方听到的，就是变声后的声音。
> L19: - **真·本地 AI 实时推理**：基于 RVC 音色转换，ONNX Runtime 在手机 CPU 上运行，录音全程不上传。
> L52: 2. **安装并启动 Shizuku**（Android 11+ 可用无线调试启动，无需电脑和 Root），在 MicMask「设置 → 运行模式」选择「Shizuku 模式」并授权。

## 星数曲线

```mermaid
xychart-beta
    title "Taocrypt/MicMask 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 0 --> 237
    line [5, 22, 36, 56, 70, 85, 95, 109, 125, 148, 162, 216]
```

2026-11-26 5 → 2026-12-09 216（+211）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `352f7b41a8ed` · [字段定义](../../DATASET.md)*
