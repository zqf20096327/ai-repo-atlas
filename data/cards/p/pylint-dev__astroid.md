# pylint-dev/astroid

⭐ 591 · Python · LGPL-2.1 · 推送 2026-12-15 · [GitHub](https://github.com/pylint-dev/astroid) · [官网](https://pylint.readthedocs.io/projects/astroid/en/latest/) · 组织维护

**为 pylint 等项目提供 Python 源码统一 AST 表示的库**

astroid 是一个 Python 源码表示库，目标是为 Python 源码提供通用基础表示，当前作为 pylint 静态分析能力的支撑库。它基于内置 _ast 模块生成的树，通过递归遍历重建为扩展 AST，新节点类带有面向不同用途的附加方法与属性，包含静态推断与局部命名作用域的支持，还可通过检视运行中对象构建部分树。安装使用 pip，支持 editable 模式；astroid 2.0 仅支持 Python 3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | LGPL-2.1 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 _ast 重建扩展 AST，节点类含附加方法与属性
- 提供静态推断与局部命名作用域支持
- 可通过检视活动对象构建部分语法树
- 作为 pylint 的支撑库运行

## 适用场景

- 为 pylint 这类静态分析工具提供源码表示
- 需要带推断能力的 Python AST 的工具开发
- 从运行中对象检视生成部分语法树

## 场景标签

 · 领域:开发工具/代码静态分析

## 证据(README 行号)

> L20: The aim of this module is to provide a common base representation of
> L21: python source code. It is currently the library powering pylint's capabilities.
> L27: usages. They include some support for static inference and local name

## 星数曲线

```mermaid
xychart-beta
    title "pylint-dev/astroid 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-23", "2026-12-16", "2026-12-17"]
    y-axis "stars" 588 --> 592
    line [590, 589, 590, 591, 591]
```

2026-11-18 590 → 2026-12-17 591（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `994a39808b36` · [字段定义](../../DATASET.md)*
