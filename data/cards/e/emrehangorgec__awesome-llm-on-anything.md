# emrehangorgec/awesome-llm-on-anything

⭐ 30 · JavaScript · CC0-1.0 · 推送 2026-12-23 · [GitHub](https://github.com/emrehangorgec/awesome-llm-on-anything) · [官网](https://emrehangorgec.github.io/awesome-llm-on-anything/) · 个人维护

**收录在老旧/极小硬件上本地运行 LLM 的项目清单**

按设备类别（复古电脑、游戏掌机、微控制器、手机、电子书、手表、FPGA）组织的项目索引，每条记录设备、所用模型与作者报告的推理速度。清单规定推理必须在设备本体上运行，仅模拟器验证的归入 Emulator only，模型在远端运行的归入 Thin clients；速度数字引用原作者报告，未重新测试，不做排名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按复古电脑/掌机/微控制器/手机/FPGA 等类别组织的项目表
- 每条含设备规格、模型与作者报告的 tok/s 数并链接来源
- 以“推理必须在设备本体上运行”为收录规则
- 区分真实硬件、仅模拟器与瘦客户端三类条目

## 适用场景

- 查找某个老设备上跑本地 LLM 的已有移植项目
- 为嵌入式/复古硬件 LLM 移植寻找参考实现
- 按作者报告的速度浏览极端硬件案例

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L5: > Language models running locally on hardware that has no business running them.
> L7: Retro PCs, game consoles, handhelds, microcontrollers. If it has a CPU and someone got tokens out of it, it belongs 
> L9: **The one rule:** inference must run **on the device itself**, on real hardware. Devices that only talk to a model e

## 星数曲线

```mermaid
xychart-beta
    title "emrehangorgec/awesome-llm-on-anything 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-06", "2026-12-07", "2026-12-24"]
    y-axis "stars" 24 --> 31
    line [25, 26, 30, 30]
```

2026-11-25 25 → 2026-12-24 30（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b19c8c90681c` · [字段定义](../../DATASET.md)*
