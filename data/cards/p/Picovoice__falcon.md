# Picovoice/falcon

⭐ 81 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Picovoice/falcon) · 组织维护

**给开发者本地离线做说话人分离的引擎**

Picovoice 出品的端侧说话人分离（diarization）引擎，对音频切分出不同说话人的片段并标注各自时段，全部语音处理在本地完成。提供 Python/C/Web/iOS/Android 多端 SDK 与对应 demo，跨 Linux/macOS/Windows/树莓派/移动端/浏览器运行。使用需从 Picovoice Console 获取 AccessKey，并联网向 Picovoice 许可服务器验证；试用后需联系企业销售调整用量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 端侧说话人分离：切分音频并标识各说话人的时间区间
- 跨平台：桌面/树莓派/Android/iOS/四大浏览器
- 提供 Python、C、Web、iOS、Android 五类 SDK 与 demo
- v2.0.0 起支持 GPU 或多核 CPU 运行

## 适用场景

- 对录音文件做多人说话段落的分离与标注
- 在无云端依赖的本地流程中处理语音数据
- 在移动端或浏览器应用内集成说话人分离功能

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L16: Falcon is an on-device speaker diarization engine. Falcon is:
> L29: Speaker diarization, a fundamental step in automatic speech recognition and audio processing, focuses on identifyin

## 星数曲线

```mermaid
xychart-beta
    title "Picovoice/falcon 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-05", "2026-12-25"]
    y-axis "stars" 79 --> 82
    line [80, 81, 81]
```

2026-11-26 80 → 2026-12-25 81（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `641119938329` · [字段定义](../../DATASET.md)*
