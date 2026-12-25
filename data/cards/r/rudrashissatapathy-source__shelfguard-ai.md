# rudrashissatapathy-source/shelfguard-ai

⭐ 3 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/rudrashissatapathy-source/shelfguard-ai) · [官网](https://shelfguard-ai.streamlit.app/) · 个人维护

**冷链食品剩余货架期预测与临期剩余分流路由工具**

面向易腐冷链运输场景的 Python 应用：以 Q10 Arrhenius 衰减物理模型校准的 XGBoost 回归器预测实时剩余货架期，结合 Open-Meteo 沿线天气数据，无传感器场景可用路线环境温度+运输时长作零硬件回退；TreeSHAP 提供前 3 项归因解释。含 MobileNetV3 ONNX 果蔬新鲜度 12 类分类器（CPU onnxruntime 运行），按绿/琥珀/红/变质四级输出 FEFO 调拨、动态折扣、公益救援或沼气处置路由，并以 Impact Ledger 记录节约食品量、挽回收入与避免 CO₂e 排放，支持 CSV 导出。为 HackOdisha 6.0 构建的项目。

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

- Q10 Arrhenius + XGBoost 回归器预测实时剩余货架期，TreeSHAP 前 3 项归因解释
- MobileNetV3 ONNX 果蔬新鲜度 12 类分类器，CPU 上经 onnxruntime 运行
- 四级 Save-Before-Spoil 路由（FEFO 调拨/动态折扣/夜间救援/生物气处置）
- Impact Ledger 跟踪食品节约量、收入挽回与 CO₂e 避免量并导出 CSV

## 适用场景

- 为无传感器的本地运输卡车用路线天气数据估算剩余货架期
- 通过拖动 AC/制冷失效滑块查看衰减轨迹并解释下降原因
- 对临期剩余库存生成折扣调拨或公益救援的分流决策
- 统计并导出食品节约与碳减排影响台账

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L8: In India, **30–40% of perishable produce, dairy, and poultry spoils in transit** because printed *"Best Before"* dat
> L13:  - Uses a physics-calibrated **$Q_{10}$ Arrhenius + XGBoost regressor** (`models/spoilage_model.joblib`) enriched w
> L18:  - Lightweight **MobileNetV3 ONNX** classifier (`models/produce_vision.onnx`, 12 classes across fresh/stale apple, 

## 星数曲线

```mermaid
xychart-beta
    title "rudrashissatapathy-source/shelfguard-ai 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `e5bb477877bc` · [字段定义](../../DATASET.md)*
