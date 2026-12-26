# auralis-project/auralis

⭐ 110 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/auralis-project/auralis) · [官网](https://auralis.readthedocs.io) · 组织维护

**把房间与户外 3D 模型转成脉冲响应与双耳音频**

Auralis 将室内和户外空间的 3D 模型转换为脉冲响应与双耳音频：低频采用波动模拟（FDTD），高频采用光线追踪的混合方法。README 展示了与 Treble 在 BRAS 七个场景上的对比计分表，提供可复现脚本的入口，并以 Python 包形式从源码安装，另提供文档站、示例 Notebook 与 MCP server 徽章。许可方面代码为 MIT，BRAS 模型、FABIAN 头模与 Odeon 模型分别使用不同许可，部分文件不随仓库分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 低频波动模拟 + 高频光线追踪的混合声学化引擎
- 输出脉冲响应与双耳音频，附 BRAS 场景对比计分
- 提供文档站、示例 Notebook 与 MCP server
- 代码采用 MIT 许可，第三方模型文件按各自许可分发

## 适用场景

- 为房间或户外空间的 3D 模型生成可听化音频
- 在耳机上预览空间的声学效果
- 复现 BRAS 场景上的声学预测计分研究

## 场景标签

 · 领域:声学/仿真科研工具

## 证据(README 行号)

> L16: Auralis turns 3D models of rooms and outdoor spaces into impulse responses and binaural audio.
> L17: It combines wave simulation at low frequencies with ray tracing at high frequencies.

## 星数曲线

```mermaid
xychart-beta
    title "auralis-project/auralis 星数(近 5 点)"
    x-axis ["2026-12-19", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 108 --> 112
    line [109, 110, 111, 110, 110]
```

2026-12-19 109 → 2026-12-26 110（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `5b463a636e89` · [字段定义](../../DATASET.md)*
