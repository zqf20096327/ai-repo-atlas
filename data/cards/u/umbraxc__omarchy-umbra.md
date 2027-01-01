# umbraxc/omarchy-umbra

⭐ 10 · JavaScript · MIT · 推送 2026-10-03 · [GitHub](https://github.com/umbraxc/omarchy-umbra) · [官网](https://umbraxc.github.io/umbra-repo/) · 个人维护

**为 Omarchy 用户提供本地离线生存问答助手与离线工具集**

Umbra Wiki 是一个运行在本地计算机上的离线 AI 生存助手，通过 Ollama 调用本地模型，从磁盘上的离线手册、医疗指南、维修库等资料库（按包选装，0.9–13 GB）检索并以编号引用来源作答；内置可打印的 20 页野战手册、离线 OpenStreetMap 地图下载、农场规划器、太阳系视图等工具。支持 13 个本地模型按机器配置选择切换，默认全离线，联网时可选加入 Wikipedia。提供 Windows 安装包，亦运行于 Omarchy 与任意 Arch Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地模型（Gemma/Llama/Qwen 等 13 个）经 Ollama 运行，答案带编号来源引用
- 离线资料库分包下载（27 个集合），野战手册可导出打印或存 USB
- 离线 OpenStreetMap 地图按区域下载，含等高线与饮水/避难/医疗 Essentials 图层
- 34 种场景与 30 种人格设定，答案风格随对话记忆调整

## 适用场景

- 无网络环境下查询急救、净水、避难等生存知识并核对出处
- 出行前下载国家或城市的离线地图与饮水点、医院等 essentials 数据
- 在 Omarchy 栏中一键打开本地 AI 助手进行日常问答

## 场景标签

`AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L7: Umbra Wiki is a local AI that answers from a library stored on your own
> L13: - **Offline and private**: a local AI (through Ollama) reads from offline
> L110: local AI models, each with a callsign so none look alike: **SPARK** (Gemma 3

## 星数曲线

```mermaid
xychart-beta
    title "umbraxc/omarchy-umbra 星数(近 6 点)"
    x-axis ["2026-10-18", "2026-11-02", "2026-11-06", "2026-11-08", "2026-12-31", "2027-01-01"]
    y-axis "stars" 5 --> 11
    line [7, 6, 7, 6, 10, 10]
```

2026-10-18 7 → 2027-01-01 10（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b63836da752d` · [字段定义](../../DATASET.md)*
