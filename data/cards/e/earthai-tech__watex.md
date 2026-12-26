# earthai-tech/watex

⭐ 17 · Python · BSD-3-Clause · 推送 2026-12-25 · [GitHub](https://github.com/earthai-tech/watex) · [官网](https://watex.readthedocs.io) · 组织维护

**水文地质与ML研究者：从电法数据预测地下水**

面向地下水勘探的 Python 工具包：读取野外电法数据（Res2dinv、Excel、CSV），提供电阻率成像（ERP/VES/ERT）、极化（IP/SIP/SSIP/SP）、抽水试验解释、水质对比 WHO 限值与供水优先级排序；机器学习部分在未采样区域预测涌水量、渗透率并给出不确定性区间。所有方法遵循 scikit-learn 风格的 fit/summary 接口，提供命令行与管道插件机制。版本 2.0 为完全重写，v0.3 脚本需迁移；电磁方法（MT/CSAMT）已移至 pyCSAMT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- scikit-learn 风格统一接口（fit/summary/plot，下划线结尾结果属性）
- 电法成像与激电数据读取：Res2dinv 文件、Excel、CSV
- ML 预测涌水量与渗透率，并输出不确定性区间
- 自带数据集（gbalo、bagoue），示例开箱即运行

## 适用场景

- 用电阻率剖面为钻井选址排名
- 解释抽水试验并评估长期产水量
- 野外勘测前模拟验证方案能否命中目标
- 为缺水村庄排序供水优先级

## 场景标签

 · 领域:地球科学/水文地质

## 证据(README 行号)

> L20: **WATex** is a Python toolkit for groundwater. It images the ground from electrical surveys, predicts what a site c
> L35: - 🧠 **Machine learning**: flow classes, expected flow and permeability, scored in areas that the model never saw.

## 星数曲线

```mermaid
xychart-beta
    title "earthai-tech/watex 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-24 17 → 2026-12-26 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5bb54e9dd8c7` · [字段定义](../../DATASET.md)*
