# earthai-tech/watex

⭐ 17 · Python · BSD-3-Clause · 推送 2026-12-27 · [GitHub](https://github.com/earthai-tech/watex) · [官网](https://watex.readthedocs.io) · 组织维护

**面向地下水勘探的 Python 机器学习工具包**

WATex 是用于地下水勘探的 Python 工具包：从电阻率测量数据成像地下结构、用机器学习预测站点出水量与渗透率、分析抽水试验并按 WHO 限值评估水质。所有方法遵循 scikit-learn 风格的 fit/predict 接口，输出附带不确定性区间。需要 Python 3.11+，支持 Linux/macOS/Windows，提供文档、示例与命令行用法；桌面应用 SBC 为单独收费程序。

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

- 电法成像：ERP 剖面、VES 测深与 ERT 二维断面，支持 Res2dinv/Excel/CSV 文件
- 机器学习预测流量等级、预期水量与渗透率，并给出不确定性区间
- 水文地质功能：抽水试验、长期产水量、水质对照 WHO 限值
- 统一 scikit-learn 风格接口，支持管道链与自定义插件

## 适用场景

- 钻井选址前对比多个站点的预期出水量并排序
- 用激发极化数据区分粘土层与含水层
- 模拟野外勘测方案以评估能否找到目标
- 评估村庄供水缺口并确定优先援助顺序

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L20: **WATex** is a Python toolkit for groundwater. It images the ground from electrical surveys, predicts what a site c
> L35: - 🧠 **Machine learning**: flow classes, expected flow and permeability, scored in areas that the model never saw.

## 星数曲线

```mermaid
xychart-beta
    title "earthai-tech/watex 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-28"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-24 17 → 2026-12-28 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7ab6ce4e230e` · [字段定义](../../DATASET.md)*
