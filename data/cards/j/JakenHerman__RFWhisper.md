# JakenHerman/RFWhisper

⭐ 10 · Rust · GPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/JakenHerman/RFWhisper) · [官网](https://rfwhisper.org/) · 个人维护

**给业余无线电爱好者：本地实时 AI 降噪，从射频噪声中还原弱信号**

面向业余无线电场景的本地实时降噪工具：将 DeepFilterNet3 神经语音降噪模型运行在本机，读取电台/麦克风音频，输出降噪后的音频到耳机或虚拟声卡，全程不联网。CLI 为主路径，另有 `--features gui` 后的最小 GUI，支持 A/B 对比、前后录音、遥测（延迟/CPU/丢帧）与确定性测试信号合成。限制：beta 使用原版语音模型，会把 CW 与 FT8 等数字模式当作噪声移除，需用 passthrough；尚未在实际空中录音上验证。Rust 单二进制，源码编译安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 实时降噪约 75 ms 端到端延迟，单核约 5% 占用
- 离线 WAV 降噪并输出 JSON 指标与前后频谱图页面
- A/B bypass 实时对比原始与降噪音频
- 确定性合成 SSB/CW/FT8/VHF-FM 测试信号

## 适用场景

- 短波电台接收时滤除电源/逆变器等现代射频干扰
- 数字模式（FT8/WSJT-X）前的音频链路接入虚拟声卡
- 野外 POTA 场景在树莓派上离线运行降噪

## 场景标签

 · 领域:业余无线电/DSP 音频处理

## 证据(README 行号)

> L25: RFWhisper is a **fully local, open-source, real-time ML-powered noise-reduction tool** built specifically for amate
> L80: - [x] **Real-time denoising with DeepFilterNet3**: rig / mic audio → denoiser → headphones or virtual cable (`rfwhi

## 星数曲线

```mermaid
xychart-beta
    title "JakenHerman/RFWhisper 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a7ad7a0a8b59` · [字段定义](../../DATASET.md)*
