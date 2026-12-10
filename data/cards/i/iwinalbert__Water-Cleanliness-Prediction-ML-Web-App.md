# iwinalbert/Water-Cleanliness-Prediction-ML-Web-App

⭐ 58 · Python · GPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/iwinalbert/Water-Cleanliness-Prediction-ML-Web-App) · 个人维护

**基于22项水质参数判断饮用水可饮性的Flask机器学习Web应用**

Flask Web 应用：用户输入 22 项水质参数（pH、氯含量、浊度、锰浓度等），由 scikit-learn 训练的 RandomForestClassifier 模型（model.pickle，经 Git LFS 存储）分类水体为可饮用/不可饮用。前端用 HTML/CSS，依赖 NumPy 处理数值计算；通过 pip 安装依赖后本地运行，支持 HOST/PORT/FLASK_DEBUG 环境变量配置。面向社区用户提供水质数据驱动的判断参考。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 项水质参数输入，输出可饮用/不可饮用分类
- RandomForestClassifier 模型经 Git LFS 分发
- Flask 本地部署，支持 HOST/PORT/调试开关环境变量

## 适用场景

- 评估水源是否可饮用
- 教学演示机器学习分类流程
- 社区水质检测数据录入与判定

## 场景标签

 · 领域:环境/水质评估

## 证据(README 行号)

> L19: The Water Potability Prediction project is a web application designed to assist in evaluating the drinkability of w
> L24: * Machine Learning: scikit-learn (`RandomForestClassifier`)
> L30: To start the project, clone the repository, pull the LFS model binary, install dependencies using `pip install -r r

## 星数曲线

```mermaid
xychart-beta
    title "iwinalbert/Water-Cleanliness-Prediction-ML-Web-App 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 57 --> 59
    line [58, 58]
```

2026-12-09 58 → 2026-12-10 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `03cc67fee3d1` · [字段定义](../../DATASET.md)*
