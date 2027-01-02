# ABLingss/TideSvc

⭐ 3 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ABLingss/TideSvc) · [官网](https://ablingss.github.io/TideSvc-Demo/) · 组织维护 · 中文 README

**60M 参数双语零样本歌声转换框架，支持离线合成与低延迟流式**

TideSVC 提供 44.1 kHz 的普通话与英语零样本歌声转换（SVC），单个检查点（TideSVC-1226.pth）同时支持离线文件转换与实时流式推理，提供 quality/speed/low-latency 三种 CLI 预设与流式 Python API（增量喂入 PCM 数据块）。支持半音音高偏移与确定性种子控制，并附批量评测脚本与双语文本基准协议。面向歌声合成与转换研究者及实时变声应用开发者。代码为 MIT 许可，模型权重仅限非商业学术研究使用，且要求对源/目标声音取得授权与表演者同意。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单检查点统一离线合成与实时流式（0.035 RTF / 0.68 GiB 显存）
- 零样本支持未听过的普通话与英语歌手，带半音移调与种子控制
- 提供流式 Python API，支持增量 PCM 输入与会话预计算
- 附双语批量评测脚本（OpenSinger/M4Singer/PopBuTFy 协议）

## 适用场景

- 将歌声转换为普通话或英语目标歌手音色
- 实时流式变声/歌声转换部署
- 按基准协议批量评测 SVC 模型效果

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L18: **TideSVC** is a compact **60M-parameter** zero-shot bilingual (Mandarin & English) singing voice conversion framew
> L20: - **Single Checkpoint, Unified Modes**: Powers both offline synthesis (**0.073 RTF**) and bounded-context real-time

## 星数曲线

```mermaid
xychart-beta
    title "ABLingss/TideSvc 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f083511c8cb8` · [字段定义](../../DATASET.md)*
