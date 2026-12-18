# frenchmarcel/auralis

⭐ 107 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/frenchmarcel/auralis) · [官网](https://auralis.readthedocs.io) · 个人维护

**把房间/户外3D模型转为脉冲响应与双耳音频的声学引擎**

Auralis 将房间与户外空间的 3D 模型转换为脉冲响应与双耳音频：低频采用波动模拟，高频采用光线追踪的混合机制，主题标签含 FDTD、ambisonics、CUDA。README 提供基于 git clone 与 pip 的源码安装方式，附文档站点、MCP server 页面与示例 notebooks，并给出与 Treble 在 BRAS 七个场景上的实测对比表及复现入口。仓库内不包含需 Odeon 许可的模型文件与 FABIAN 头部数据。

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

- 低频波动模拟+高频光线追踪的混合引擎
- 输出脉冲响应与双耳音频
- 提供 MCP server 与示例 notebooks
- 基于 BRAS 七场景的实测对比及复现脚本入口

## 适用场景

- 从房间 3D 模型生成可戴耳机试听的声学渲染
- 对比不同声学模拟方法与商业工具的预测结果
- 为厅堂或户外空间做可听化研究

## 场景标签

 · 领域:声学/科学计算

## 证据(README 行号)

> L16: Auralis turns 3D models of rooms and outdoor spaces into impulse responses and binaural audio.
> L17: It combines wave simulation at low frequencies with ray tracing at high frequencies.

## 星数曲线

```mermaid
xychart-beta
    title "frenchmarcel/auralis 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 0 --> 117
    line [3, 5, 106, 107, 106, 107]
```

2026-11-27 3 → 2026-12-18 107（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `b1117196d766` · [字段定义](../../DATASET.md)*
