# Daniele-Cangi/Derivative

⭐ 18 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Daniele-Cangi/Derivative) · 个人维护

**从自然语言需求生成 Python 软件并经独立验证后才打包的开发工具**

Derivative 是由 Forge 管道驱动的软件生成系统：将自然语言需求编译为结构化契约与类型化义务，生成 Python 候选实现，在无网络、只读根文件系统的 Docker 沙箱中独立执行验证，验证通过（verified）才允许打包，失败则标记 validation_failed，约束矛盾时输出不可行性证明。支持 CLI、REST 服务、数据管道与库四类产物，提供 OpenAI 模型回退的确定性能力配置，运行结果分为三种构建结局并记录类型化证据。限制：不支持既有仓库编辑、其他语言、前端生成与任意软件的形式化验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 需求→契约→生成→沙箱验证→打包的流水线，生成代码不能自我认证正确性
- 三种明确构建结局：verified / validation_failed / infeasible_proven（附证据证书）
- 沙箱隔离验证：无网络、只读根文件系统、资源限制、环境白名单
- 按能力分档安装：SymPy、Z3、NetworkX、pgmpy、DoWhy、Qiskit 等运行时按需加载

## 适用场景

- 把自然语言需求转成带测试的 Python CLI 或 REST 服务
- 要求生成代码必须通过独立验证后才可交付的工程流程
- 约束矛盾的需求自动产出不可行性证明

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L15: Give Derivative a natural-language software requirement. **Forge** turns it into a structured contract, builds a Py
> L143: - Greenfield Python CLI, REST service, data pipeline, and library artifacts.
> L54: **Derivative** is the broader computational reasoning substrate behind this process. **Forge** is the software-buil

## 星数曲线

```mermaid
xychart-beta
    title "Daniele-Cangi/Derivative 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-29 18 → 2026-12-28 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ec6defb037e2` · [字段定义](../../DATASET.md)*
