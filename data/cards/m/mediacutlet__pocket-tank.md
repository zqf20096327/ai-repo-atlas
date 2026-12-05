# mediacutlet/pocket-tank

⭐ 315 · C · NOASSERTION · 推送 2026-12-01 · [GitHub](https://github.com/mediacutlet/pocket-tank) · [官网](https://pocketank.com) · 个人维护

**在 ESP32-S3 上离线运行 14M 模型驱动虚拟鱼缸**

一个完整嵌入式项目：14.3M 参数 transformer（从 26B 教师蒸馏成 7.56 MB 4-bit 文件）在 ESP32-S3 微控制器上离线推理，为虚拟鱼做出进食、躲避、探索等目标决策；反射层以 25-30 fps 渲染运动，推理在第二核运行、权重从 flash 内存映射。仓库含训练好的模型、蒸馏流水线、PC 模拟器与四种 Waveshare 板的固件，可从浏览器直接安装固件，v0.4.4 alpha。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14.3M 参数模型蒸馏为 7.56 MB 4-bit 文件，从 flash 直接运行
-  llama2.c 风格 4-bit 推理引擎，SIMD 点积、权重内存映射
- 支持四款 Waveshare ESP32-S3 板，浏览器即可安装固件
- 含 PC 模拟器、蒸馏流水线与 51,613 条教师标注训练数据

## 适用场景

- 在 ESP32-S3 上离线运行小型 LLM 做决策
- 学习模型蒸馏与嵌入式量化推理流程
- 养育带成长、信任与里程碑系统的虚拟宠物

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L6: A 14-million-parameter transformer, distilled from a 26-billion-parameter
> L9: explore, socialize, rest, or flee. No network. No cloud. The whole brain is a
> L78: - **LLM advisor** (`llm/`). A llama2.c-style 4-bit inference engine, a

## 星数曲线

```mermaid
xychart-beta
    title "mediacutlet/pocket-tank 星数(近 21 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 247 --> 321
    line [261, 253, 271, 272, 274, 275, 278, 282, 284, 285, 286, 288, 289, 290, 292, 293, 294, 300, 306, 312, 315]
```

2026-11-02 261 → 2026-12-05 315（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `090a8bc0fcd8` · [字段定义](../../DATASET.md)*
