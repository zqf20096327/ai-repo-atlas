# center-for-threat-informed-defense/technique-inference-engine

⭐ 75 · Jupyter Notebook · Apache-2.0 · 推送 2026-11-10 · [GitHub](https://github.com/center-for-threat-informed-defense/technique-inference-engine) · [官网](https://ctid.io/tie) · 组织维护

**从已观测战术预测 ATT&CK 技术的 ML 模型**

MITRE 中心维护的机器学习模型：输入先前观测到的 ATT&CK 技术序列，预测对手可能关联的后续技术，帮助网络防御者补全对手行为画像。附带 5 万余条技术观测、覆盖 Enterprise v20.1 达 89% 的公开 CTI 数据集，并提供可在浏览器运行的网站、本地运行与训练自定义模型的 Python Notebook。使用需具备机器学习工程背景以自行训练或修改模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从已观测技术预测关联 ATT&CK 技术
- 50,633 条技术观测 / 6,269 份 CTI 报告的数据集
- 覆盖 ATT&CK Enterprise v20.1 达 89%
- 提供 Python Notebook 供本地训练自定义模型

## 适用场景

- 根据已观测的对手战术预测其下一步技术
- 在自有 CTI 数据上训练定制推理模型
- 为威胁情报报告补充 ATT&CK 技术标注

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: The Technique Inference Engine (TIE) allows cyber defenders to forecast an adversary's
> L6: next steps by predicting associated MITRE ATT&CK>)
> L31: |Technique Inference Engine (Python Notebook)|Run TIE locally and modify the code or training data to build custom 

## 星数曲线

```mermaid
xychart-beta
    title "center-for-threat-informed-defense/technique-inference-engine 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-12-08"]
    y-axis "stars" 73 --> 76
    line [74, 75, 75]
```

2026-11-08 74 → 2026-12-08 75（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `0d70d53be3df` · [字段定义](../../DATASET.md)*
