# DDharm007/Orbital-Sentinel

⭐ 6 · Python · 推送 2026-12-08 · [GitHub](https://github.com/DDharm007/Orbital-Sentinel) · 个人维护

**面向研究者的航天器遥测异常检测研究平台**

围绕 NASA SMAP/MSL Telemanom 基准数据构建的研究平台：数据管线下载并校验固定版本的基准数据，训练 Isolation Forest、LSTM forecaster、LSTM autoencoder、GRU forecaster 四种检测器，推理服务对历史遥测打分并将检出分组为带严重度与解释的事件存入数据库；评估管线输出点级/事件级指标、混淆计数、阈值对比与运行时报告。FastAPI 提供数据集、模型、异常、评估与回放路由，Next.js 界面含遥测浏览、模型实验室、历史回放等七类面板。仅分析匿名化历史数据，不连接真实航天器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四种异常检测模型训练与本地 checkpoint 管理
- 检出事件分组、严重度打分与解释生成
- 评估报告覆盖指标、混淆计数、阈值对比与消融
- WebSocket 历史遥测回放（速度/暂停/恢复控制）

## 适用场景

- 在 SMAP/MSL 基准数据上复现并对比异常检测方法
- 浏览遥测通道并叠加模型打分排查异常区间
- 对模型训练评估结果做指标与混淆矩阵比较

## 场景标签

`科研工具` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L26: 2. **Trains anomaly detectors.** The model pipeline trains an Isolation Forest, LSTM forecaster, LSTM autoencoder, 
> L27: 3. **Scores telemetry.** The inference service returns historical telemetry, optional model scores, and predictions

## 星数曲线

```mermaid
xychart-beta
    title "DDharm007/Orbital-Sentinel 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-15", "2026-12-18"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-10 5 → 2026-12-18 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `2956efc4381c` · [字段定义](../../DATASET.md)*
