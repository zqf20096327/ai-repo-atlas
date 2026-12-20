# tanmay-madan/Aortica

⭐ 4 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/tanmay-madan/Aortica) · [官网](https://aortica-heart.streamlit.app/) · 个人维护

**给医研人员做可解释心血管风险评分的原型系统**

输入五项生命体征，用四种推理引擎（Mamdani 模糊推理、Sugeno TSK、NumPy 前馈神经网络、混合综合评分）输出心脏风险分，并以自然语言解释每条触发规则与依据；另提供 A* 检查规划、治疗 what-if 瀑布图、相似患者检索、GA/PSO 调参收敛图表与 CSV/HTML 报告导出。全流程本地运行，无 API key、无云服务、无数据库。README 明确声明为研究原型，非医疗器械，参数为模拟值。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四种推理引擎并给出触发规则的临床解释与 3D 模糊控制面
- A* 搜索规划最低成本诊断检查序列，并与 Greedy/爬山法对比
- 遗传算法选生物标志物、粒子群调模糊隶属边界，附收敛图
- 导出 HTML 患者报告、会话登记与 CSV 队列数据

## 适用场景

- 输入患者体征，得到带规则解释的心脏风险评分
- 用 what-if 瀑布图查看各干预对风险的降幅
- 规划达到确诊置信度的最低成本检查序列
- 在 UCI Cleveland 心脏病数据集上做模型实验与调参

## 场景标签

 · 领域:医疗健康/科研工具

## 证据(README 行号)

> L19: **Aortica** is an explainable decision-support system for cardiovascular risk. Enter five vitals and it scores card
> L32: Mamdani fuzzy inference (16 guideline rules), Sugeno TSK, a NumPy neural network (5 → 16 → 8 → 1) and a blended com
> L87: Everything runs locally: no API keys, no cloud services, no database.

## 星数曲线

```mermaid
xychart-beta
    title "tanmay-madan/Aortica 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-19", "2026-12-20"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-16 3 → 2026-12-20 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ec02cf6783f9` · [字段定义](../../DATASET.md)*
