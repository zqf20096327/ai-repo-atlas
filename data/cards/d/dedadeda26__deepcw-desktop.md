# dedadeda26/deepcw-desktop

⭐ 3 · TypeScript · AGPL-3.0 · 推送 2026-11-27 · [GitHub](https://github.com/dedadeda26/deepcw-desktop) · 个人维护 · 中文 README

**给业余无线电爱好者的离线 Windows CW 神经网络解码桌面应用**

基于 e04 官方神经网络 CW 解码引擎（deepcw-engine）的 Windows 桌面封装，非官方但内核与模型沿用原版。提供质量预设切换（对应 12/18/30 秒解码窗口）、50–1400 Hz 带宽流式解码、wav/mp3 等录音回放解码，以及 DSP 前端滤波（音调锁定、自适应带通、Wiener 降噪等）。加入电台 CAT 控制（Kenwood/Yaesu/Icom 协议）与 WSJT-X UDP 输出，对接 N1MM+/JTAlert/GridTracker。Electron 构建，中英双语界面，通过 GitHub Releases 分发，离线运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 神经网络 CW 流式解码，50–1400 Hz 带宽连续可调，数秒出字
- DSP 前端滤波：音调锁定跟踪、自适应带通、Wiener 降噪、工频陷波
- 多信号模式自动跟踪多条 CW 并逐条显示频率与文字
- 电台 CAT 控制（Kenwood/Elecraft、Yaesu、Icom CI-V）与 WSJT-X UDP 输出

## 适用场景

- 离线解码摩尔斯电报信号，无需联网即可使用
- 通联时与电台联动，把解码文字通过 UDP 送进 N1MM+ 等比赛软件
- 拖入录音文件回放解码，分析此前的接收记录

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: Windows 桌面版的 DeepCW：解码内核与模型完全沿用 e04 的官方神经网络 CW 解码器，在此基础上重做了界面（中英双语、标签式设置），并加入**电台 CAT 控制**和**比赛软件（N1MM / JTAlert / G
> L13: - 质量预设：均衡（默认）/ 高精度 / 快速，模型与解码窗口（12 / 18 / 30 s）随之切换，并记住上次选择
> L91: - 解码引擎与模型：© 2026 **e04** — web-deep-cw-decoder / deepcw-engine，AGPL-3.0-only。模型文件为官方网页应用原样分发，版权归作者，仅供个人非商业离线使用，作者要求


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `326acbe333f4` · [字段定义](../../DATASET.md)*
