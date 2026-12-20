# auto-differentiation/xad-py

⭐ 22 · C++ · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/auto-differentiation/xad-py) · [官网](https://www.xcelerit.com/xad/docs/) · 组织维护

**给 Python 程序计算精确一阶/二阶导数的自动微分库**

XAD 自动微分库的 Python 绑定：对程序中的函数计算精确导数，提供前向与伴随模式一阶导数、嵌套模式二阶导数，附带 Jacobian/Hessian 辅助函数与异常安全保证。核心以 C++ 实现，NumPy 数组操作在 C++ 层整批执行。面向生产环境使用，采用 AGPL 许可，并提供面向生产场景的年度订阅商业条款。支持 Python 3.10–3.14，可构建 C++ 扩展与活动 tape 共享。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 前向/伴随一阶模式，嵌套得二阶导数，含 Jacobian/Hessian 辅助函数
- Checkpointing 与外部函数回调接口可重算嵌套记录、节省 tape 内存
- NumPy 数组操作以单个 C++ 循环执行，支持 ufunc/broadcasting/视图
- 随包提供 C++ 头文件与 CMake 配置，扩展模块可共享活动 tape

## 适用场景

- 训练神经网络或其他机器学习模型时求梯度
- 求解工程与金融中的优化问题
- 金融模型的风险评估与对冲（如 Black-Scholes Greeks）
- 物理系统仿真、机器人控制与天气预测模型中的导数计算

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L6: XAD is a library for
> L27: - **Machine Learning and Deep Learning:** Training neural networks or other

## 星数曲线

```mermaid
xychart-beta
    title "auto-differentiation/xad-py 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-12-20"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-21 21 → 2026-12-20 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3a9cf0f112bf` · [字段定义](../../DATASET.md)*
