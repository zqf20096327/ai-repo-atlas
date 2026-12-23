# continuousintelligence/ci

⭐ 103 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/continuousintelligence/ci) · [官网](https://www.continuousintelligence.co.uk) · 组织维护

**面向开发者的时间序列基础模型，零配置生成概率预测**

ci-proto 是一个时间序列预测基础模型，以 PyPI 包形式提供，通过 Python API 加载与调用。支持 2M+ 步的历史上下文、多变量联合预测、9 个分位数的概率输出；输入接受 PyTorch 张量、NumPy 数组、pandas DataFrame/Series 或 CSV 文件。可在 CPU 或 GPU 上本地运行，提供流式更新机制，在无需重建全部历史状态的情况下增量修订预测。支持过去/未来协变量与时间戳对齐，缺失值用 NaN 表示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 2M+ 步历史上下文的多变量概率预测，输出 0.1–0.9 共 9 个分位数
- 支持 PyTorch 张量/NumPy/pandas/CSV 多种输入格式与缺失值处理
- 流式（stream）模式增量更新预测而无需重处理全部历史
- CPU 与 GPU 均可本地运行，支持过去与未来协变量

## 适用场景

- 对销售、需求等业务时序做带不确定性区间的多步预测
- 多变量联动场景下借相关序列提升预测精度
- 流式数据场景下增量更新预测而不重算全量历史

## 场景标签

 · 领域:机器学习/时间序列预测

## 证据(README 行号)

> L4: # Introducing ci-proto, our frontier model that says goodbye to context windows and hello to accuracy
> L12: - **CPU and GPU support.** Run locally through the same Python API.
> L28: pip install continuousintelligence

## 星数曲线

```mermaid
xychart-beta
    title "continuousintelligence/ci 星数(近 15 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-23"]
    y-axis "stars" 83 --> 104
    line [84, 86, 87, 88, 90, 92, 93, 95, 96, 97, 98, 101, 102, 103, 103]
```

2026-11-24 84 → 2026-12-23 103（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `4a37d0c7f47b` · [字段定义](../../DATASET.md)*
