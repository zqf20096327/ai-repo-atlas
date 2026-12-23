# pmalfa31-svg/tomato-grading-ML

⭐ 18 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/pmalfa31-svg/tomato-grading-ML) · 个人维护

**番茄光学分拣 ML 平台：训练模型并导出 PLC 嵌入式运行时**

面向工业分拣线的多光谱番茄分选平台：Python 流水线从 17 列 VIS/NIR 光学数据流提取 18 个光照不变光谱特征，训练 ExtraTrees 模型按成熟度等级（Standard 0–4）或樱桃番茄品种（Cherry 5–7）分类，并将训练后的模型转译为零堆分配的 C99/C++17 与 IEC 61131-3 ST PLC 代码（目标 CODESYS、TwinCAT、TIA Portal）。附带 WebAssembly 工作台、离线触屏 HMI、ESP32/Wokwi 固件演示与 Docker 运行方式。README 注明樱桃样本量仅 23 个、验证限于单传感器条两个采集日。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型转译为零堆 C99/C++17 与 IEC 61131-3 ST PLC 代码
- 光照不变光谱特征消除 Day 1→Day 2 ADC 漂移
- 提供 WebAssembly 工作台、触屏 HMI 与 ESP32 固件演示
- Python 与 C/C++17 决策一致性在 2,647 切片上校验

## 适用场景

- 把分拣模型部署到 PLC 工业分选线
- 按买家成熟度阈值配置分选预设并估算产出
- 在 ESP32 上演示嵌入式光谱分类

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L11: Industrial multi-spectral optical tomato sorting platform combining an **illumination-invariant Python ML pipeline*
> L107: Trained `np.float32` ensembles transpile directly into both a **zero-heap ISO C99 & C++17 Function Block SDK** (`p

## 星数曲线

```mermaid
xychart-beta
    title "pmalfa31-svg/tomato-grading-ML 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-24 18 → 2026-12-23 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `6243984657d4` · [字段定义](../../DATASET.md)*
