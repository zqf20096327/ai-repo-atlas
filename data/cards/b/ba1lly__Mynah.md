# ba1lly/Mynah

⭐ 10 · Python · NOASSERTION · 推送 2026-08-18 · [GitHub](https://github.com/ba1lly/Mynah) · [官网](https://github.com/ba1lly/Mynah) · 个人维护

**本地录制并转录 Discord 语音通话，自带说话人标注**

Windows 桌面应用，通过 Discord 本地 RPC（named pipe）捕获语音通话音频，无需 bot 加入频道。转录由 WhisperX 完成；Discord 通话的说话人标签直接取自平台的 SPEAKING_START/STOP 事件作为 ground truth，非 Discord 来源回退到 pyannote 声学聚类（需 HF token）。音频捕获、转录、存储均在本地完成。提供一键安装器与开发者 bootstrap 脚本，仅支持 Windows，GPU 加速仅限 NVIDIA CUDA。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无 bot、无云端上传，音频捕获/转录/存储全本地
- Discord SPEAKING_* 事件作为 ground-truth 说话人标签，pyannote 聚类仅为回退
- 支持 Mic+System / Mic only / System only 三种音频源与 WASAPI loopback 设备选择
- 一键安装器自动检测驱动并选择 CUDA 或 CPU 构建，支持断点续装

## 适用场景

- 会后自动生成分说话人的会议纪要
- 录制并转录 1-on-1 或群组 DM 通话
- 隐私敏感场景下离线保存通话存档与转录文本

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: > **Record Discord voice calls and transcribe them locally with accurate per-speaker labels — no bot, nothing leaves
> L11: - **Ground-truth speaker labels.** Mynah subscribes to Discord's own per-user `SPEAKING_START` / `SPEAKING_STOP` ev
> L93: |**OS**|Windows 10 1903+|Windows 11|WASAPI loopback + named-pipe IPC. No Linux/Mac support.|

## 星数曲线

```mermaid
xychart-beta
    title "ba1lly/Mynah 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-21 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3e54908406b9` · [字段定义](../../DATASET.md)*
