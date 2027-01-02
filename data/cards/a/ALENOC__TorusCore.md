# ALENOC/TorusCore

⭐ 7 · KiCad Layout · CERN-OHL-S-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/ALENOC/TorusCore) · 个人维护

**容纳四枚 Axera AI 模块的 PCIe 开源硬件载卡设计**

开源硬件载卡设计：一块双槽 PCIe 卡内容纳四个 Axera A256S 模块，以环形 AXLink 互联并共享散热风道，单卡最高 512 GB LPDDR5X，用于在普通 PC 上运行大语言模型。模块间重负载走板载环，PC 插槽仅需 PCIe 3.0 x4；每模块带 M.2 SSD 槽与 SFP+ 网口。当前处于设计阶段（revision 1.7，KiCad 10），所有数据为计算值而非实测，板已布线但从未制造，README 明确警告不要下单。一人业余维护，欢迎独立评审。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | CERN-OHL-S-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四枚 Axera A256S 模块环形互联，最高 512 GB LPDDR5X
- 模块间重负载走板载 AXLink 环，PCIe 3.0 x4 即够
- 双槽风道散热设计并给出热/信号/电源仿真结果表
- 硬件 CERN-OHL-S-2.0、固件 MIT、软件 Apache-2.0 分项许可

## 适用场景

- 在普通 PC 上以最大内存容量运行大语言模型推理
- 评审或复用一份完整的开源 AI 加速卡 KiCad 设计
- 研究多 AI 模块 PCIe 载卡的散热与信号完整性方案

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L27: TorusCore is an open hardware carrier card that runs large language models on a normal PC. It holds four Axera A256
> L62: > **Parts may change over time.** TorusCore has one goal: a platform for AI inference at the lowest possible price,

## 星数曲线

```mermaid
xychart-beta
    title "ALENOC/TorusCore 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 8
    line [4, 7, 7]
```

2026-12-31 4 → 2027-01-02 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `cdea8bce2734` · [字段定义](../../DATASET.md)*
