# jcmgray/autoray

⭐ 179 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/jcmgray/autoray) · [官网](https://autoray.readthedocs.io) · 个人维护

**面向 ML 开发者的张量运算后端自动分派库**

autoray 是一个轻量 Python 库，提供自动分派机制，使同一份代码可在 numpy、pytorch、jax、tensorflow 等多个 numpy 风格后端间运行。核心 API 包括 do 函数（按函数名与参数自动查找并缓存对应后端实现）、autoray.numpy 模块（可作现有代码的替代导入并设置临时默认后端）、get_namespace（获取带默认设备/数据类型的后端命名空间）。还支持延迟追踪计算、共享中间量与折叠常量、统一接口编译，以及通过 register_backend/register_function 动态注册自定义后端与函数。文档位于 autoray.readthedocs.io。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动分派机制使代码后端无关，覆盖 numpy/pytorch/jax/tensorflow 等
- autoray.numpy 模块可替代导入并设置临时默认后端
- 支持延迟追踪、中间量共享与常量折叠
- 可动态注册自定义后端与函数

## 适用场景

- 编写一份代码在多个张量库后端间切换运行
- 在计算前做延迟追踪以共享中间结果、优化表达式
- 为自有 numpy 风格 API 的库接入统一分派

## 场景标签

 · 领域:科学计算/张量运算基础设施

## 证据(README 行号)

> L10: `autoray` is a lightweight python AUTOmatic-arRAY library for
> L12: *automatic* dispatch mechanism

## 星数曲线

```mermaid
xychart-beta
    title "jcmgray/autoray 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-16", "2026-12-18", "2026-12-31"]
    y-axis "stars" 175 --> 180
    line [176, 177, 178, 179, 179]
```

2026-12-01 176 → 2026-12-31 179（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `e03af5f45f6c` · [字段定义](../../DATASET.md)*
