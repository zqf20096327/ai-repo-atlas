# auralis-project/auralis

⭐ 212 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/auralis-project/auralis) · [官网](https://auralis.readthedocs.io) · 组织维护

**把房间与户外3D模型转为脉冲响应与双耳音频的引擎**

Auralis 是一个声学可听化引擎：读取房间和户外空间的 3D 模型，生成脉冲响应与双耳音频；低频采用波动模拟，高频采用光线追踪的混合方法。以 Python 包形式安装，要求 Linux 与 Python 3.9+，x86_64 wheel 内含 CPU 库，CUDA 版需从源码构建。README 提供 BRAS 基准场景的对比结果与复现入口，并包含 MCP server 文档、笔记本示例；部分模型与头模素材来自第三方、按各自许可使用且仓库不含这些文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合方法：低频波动模拟 + 高频光线追踪
- 从 3D 模型生成脉冲响应与双耳音频输出
- 提供 MCP server 与 Jupyter 笔记本示例
- 内置 BRAS 七个场景的评测结果与复现脚本入口

## 适用场景

- 为房间声学设计生成可听化试听音频
- 对户外空间做脉冲响应仿真并在耳机上试听
- 复现 BRAS 基准上的可听化评测结果

## 场景标签

 · 领域:声学/音频仿真

## 证据(README 行号)

> L16: Auralis turns 3D models of rooms and outdoor spaces into impulse responses and binaural audio.
> L17: It combines wave simulation at low frequencies with ray tracing at high frequencies.

## 星数曲线

```mermaid
xychart-beta
    title "auralis-project/auralis 星数(近 10 点)"
    x-axis ["2026-12-19", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 99 --> 222
    line [109, 110, 111, 110, 127, 143, 176, 195, 212, 212]
```

2026-12-19 109 → 2027-01-02 212（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `48937ae69b59` · [字段定义](../../DATASET.md)*
