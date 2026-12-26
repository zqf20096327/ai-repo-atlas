# pfig-dev/pfig

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/pfig-dev/pfig) · [官网](https://pfig.dev) · 个人维护

**面向 ML 工作流的声明式 Python 对象配置 DSL**

pfig 用一个小型严格 DSL 分离构建什么（算法）与如何运行（环境），通过 provider 惰性配方、共享/新实例、include 命名空间、override 分层、external 运行时输入等机制组织配置；CLI 提供 validate/run/diff/fmt/bundle/replay/view 等命令，附带格式化器、编辑器 LSP（可选 extra）与浏览器端依赖图查看器。README 声明配置为受信任输入、非沙箱格式，运行时可能导入模块、克隆仓库并安装依赖。起源于 Ocado Group 工作期间，现由个人维护。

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

- provider 惰性配方与 @name/@name() 共享/新实例机制
- include/override/external 支持模块化与分层配置
- 快照机制：config bundle、Git 补丁与环境捕获
- 内置 LSP 与浏览器依赖图查看器

## 适用场景

- 为机器学习训练与实验管理声明式配置对象依赖
- 通过快照与 bundle 复现实验环境
- 在编辑器中获得 .pfig 文件的诊断与补全

## 场景标签

 · 领域:开发工具/ML 配置

## 证据(README 行号)

> L10: pfig separates *what* you build (algorithm) from *how* you run it (environment). Built for ML workflows.
> L122: - **AI agent rules:** Run `pfig install-rules <agent>` in your project to install rules that teach AI coding agent
> L148: `pfig` originated during work at **Ocado Group plc** and is now personally maintained. **Ocado Group plc** is grat

## 星数曲线

```mermaid
xychart-beta
    title "pfig-dev/pfig 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1facb2967d4f` · [字段定义](../../DATASET.md)*
