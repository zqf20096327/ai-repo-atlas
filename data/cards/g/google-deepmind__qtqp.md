# google-deepmind/qtqp

⭐ 38 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/google-deepmind/qtqp) · 组织维护

**纯 Python 实现的凸二次规划内点法求解器库**

qtqp 是用纯 Python 实现的原始-对偶内点法求解器，用于求解凸二次规划（P 为零矩阵时退化为线性规划），在存在解时返回原始-对偶解，否则返回不可行性证书。提供 pip 安装与 qtqp.QTQP 类接口，支持多种线性求解后端（MKL Pardiso、QDLDL、CUDSS、CHOLMOD、UMFPACK、MUMPS 等）、Ruiz/AUGMENTED 平衡策略、GMRES/Richardson 精化、Gondzio 中心校正与热启动。仓库顶部声明已废弃，建议改用 cpo3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原始-对偶内点法求解凸 QP/LP，返回解或不可行性证书
- 多种可选 KKT 线性求解后端（MKL Pardiso、QDLDL、CUDSS、CHOLMOD、UMFPACK、MUMPS 等）
- 支持 Ruiz/AUGMENTED 平衡、GMRES/Richardson 精化、热启动与自适应步长

## 适用场景

- 为优化或控制问题求解凸二次规划
- 需要 LP 求解时将 P 置零使用
- 在平台允许的条件下选择 GPU 后端加速 KKT 求解

## 场景标签

 · 领域:科学计算/数值优化

## 证据(README 行号)

> L15: The cutie QP solver is a primal-dual interior point method for solving
> L16: convex quadratic programs (QPs), implemented in pure python. It solves the

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/qtqp 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-02"]
    y-axis "stars" 37 --> 40
    line [39, 38, 38]
```

2026-12-03 39 → 2027-01-02 38（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `4b18ea6cc7be` · [字段定义](../../DATASET.md)*
