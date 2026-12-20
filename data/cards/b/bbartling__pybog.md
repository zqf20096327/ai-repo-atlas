# bbartling/pybog

⭐ 22 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/bbartling/pybog) · 个人维护

**面向楼宇控制工程师：用 Python 生成 Niagara kitControl 线图 .bog 文件**

PyBog 是一个 Python 库，将 Niagara kitControl 线图构建为带类型校验的组件图并写入 .bog 文件；链接依据 slot 本体校验，可导入 ASHRAE Standard 231（CDL）JSON 并转换为 kitControl 块，路线图指向完整 CDL-to-Niagara 编译器与离线一致性检查。验证环节由 obc（Normal Framework CDL 编译器）作参考编译检查、OCE 作独立仿真检查，结果按 pass/fail/skip/unsupported 记录。通过 git clone 后 pip/uv 以 editable 模式安装，Python 3.10–3.14 在 CI 中测试；README 未描述 AI 相关功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- typed kitControl 组件图构建与 slot 本体链接校验，输出 .bog 文件
- ASHRAE Standard 231（CDL）JSON 导入为 kitControl 块（41 精确/63 近似映射）
- obc 参考编译 + OCE 独立仿真的双引擎离线一致性验证
- 生成文件附 Validation StringWritable 记录三个引擎的判定与锁定版本

## 适用场景

- 用 Python 脚本批量生成 Niagara 线图并在 Workbench 导入
- 将 CDL 控制序列转换为 Niagara kitControl 实现并离线校验一致性
- 为 HVAC 控制逻辑搭建带校验的组件图工具链

## 场景标签

 · 领域:楼宇自动化/控制工程工具

## 证据(README 行号)

> L3: PyBog is a Python library for building Niagara `kitControl` wire sheets as a typed component graph and writing them 
> L42: |Typed `kitControl` graph, slot validation, converters|Done|

## 星数曲线

```mermaid
xychart-beta
    title "bbartling/pybog 星数(近 6 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-19", "2026-12-20"]
    y-axis "stars" 16 --> 23
    line [17, 18, 20, 21, 22, 22]
```

2026-12-06 17 → 2026-12-20 22（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 low · 依据 README sha `0ddc9afdabe7` · [字段定义](../../DATASET.md)*
