# mad-lab-fau/tpcp

⭐ 21 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/mad-lab-fau/tpcp) · [官网](https://tpcp.readthedocs.io/en/latest/) · 组织维护

**面向科研人员的复杂算法评估流水线与数据集工具库**

tpcp 是一个 Python 库，提供面向对象的数据集类和算法/流水线类（带 run 与 optimize 接口），并实现交叉验证、网格搜索等评估构造，用于非表格数据、多数据源、非传统 ML 算法等复杂评估问题。通过 pip 或 uv 安装，附带 JOSS 论文引用与端到端示例；参数优化部分定位为当 sklearn 等专用框架不适用时的统一 API 方案。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对象化 Dataset 类，支持切分、迭代、查询与懒加载/缓存
- 算法与流水线统一 run/self_optimize 接口，适配无 fit 步骤的传统算法
- 内置交叉验证、网格搜索等评估构造并检测常见错误
- 提供 agent skills 打包安装（tpcp install-skills）

## 适用场景

- 对多参与者、多天连续传感器记录做按参与者切分的交叉验证评估
- 开发跨库域、不符合 fit-predict 范式的自定义算法并标准化评估流程
- 把多模态数据源封装为自文档化的 Python 数据集类
- 统一复现多个算法在相同训练-测试划分下的对比评估

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L10: A generic way to build object-oriented datasets and algorithm pipelines and tools to evaluate them.
> L50: With `tpcp` we want to provide a flexible framework to approach such complex problems with structure and confidence
> L63:  This allows to use the same concepts and code interfaces from simple algorithms that just require a grid search to

## 星数曲线

```mermaid
xychart-beta
    title "mad-lab-fau/tpcp 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-24 21 → 2026-12-23 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c75683373c7c` · [字段定义](../../DATASET.md)*
