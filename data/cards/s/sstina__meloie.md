# sstina/meloie

⭐ 12 · Python · MIT · 推送 2026-06-15 · [GitHub](https://github.com/sstina/meloie) · 个人维护 · 中文 README

**Windows 实时 RVC 变声工具：麦克风经模型推理输出到虚拟声卡**

面向 Windows 的实时 RVC（检索式变声）变声器：系统默认麦克风音频经流式推理引擎（持久缓冲、F0 连续性、SOLA 缝合）处理，渲染到 VB-CABLE 供 Discord/OBS/录制软件作为麦克风使用。仅支持 v2（768 维）模型，v1 模型加载时被拒绝。引擎复用 Applio 推理核心，采用基于 CDF 的 F0 映射用于男转女变声。提供 PySide6 图形界面与命令行，含模型融合、离线推理健康检查与运行指标输出。失败时回退输出用户原声以保持链路存活。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时 RVC 推理管线：麦克风→模型→VB-CABLE→下游应用
- CDF/分位数 F0 映射，面向男转女变声
- 融合多个同架构 v2 模型生成新音色（GUI 或 CLI）
- 引擎故障时自动回退输出用户原声

## 适用场景

- 在 Discord/OBS 语音场景中以训练好的目标音色实时说话
- 将多个自己拥有的 RVC 模型融合为新音色
- 用离线推理工具排查模型与音频路由问题

## 场景标签

 · 领域:音频/实时语音转换

## 证据(README 行号)

> L1: # Meloie — a realtime RVC voice changer (v2)
> L8:   -> Python pipeline (StreamingRvcEngine: persistent buffer + F0 continuity + RVC inference)
> L18: Meloie is a **real-time RVC voice changer** (real-time **Retrieval-based Voice

## 星数曲线

```mermaid
xychart-beta
    title "sstina/meloie 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-08"]
    y-axis "stars" 9 --> 13
    line [10, 12, 12]
```

2026-12-02 10 → 2026-12-08 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `127e1bc84193` · [字段定义](../../DATASET.md)*
