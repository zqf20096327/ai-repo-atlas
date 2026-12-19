# agent0ai/a0lite

⭐ 344 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/agent0ai/a0lite) · [官网](https://agent-zero.ai) · 组织维护

**极简终端 AI Agent：零依赖、单工具执行开发与运维任务**

将 Agent Zero 的扩展系统、插件与代码执行机制重构成极小体积的终端 Agent：仅以终端为唯一工具，零运行时依赖（仅用 Python 标准库），系统提示词含工具与技能共 552 token，支持全局/目录/会话三级设置，插件可包装或替换核心函数，无遥测。面向开发者与运维使用者，安装提供安装脚本、pip（需 Python 3.12+）与源码三种途径，Windows 需在 WSL 内运行。README 附带与 Pi 的对比指标及跨 4 个模型的 25 项任务基准报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单工具（终端）设计，零外部依赖，仅用 Python 标准库运行
- 可扩展：187 个可扩展函数，插件可包装或替换核心函数
- 全局/目录/会话三级配置，就近生效
- 无遥测，提供社区插件发布渠道

## 适用场景

- 在终端中让 Agent 完成调试与开发任务
- 通过 Agent 进行系统健康检查与 OS/服务器管理
- 在 iPhone 等移动设备上经 Pocket Distro 运行 Agent

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L17: Agent Zero’s extension system, plugins and code execution, rebuilt into the smallest possible terminal agent.
> L19: - **One tool, the terminal.** More efficiency, freedom, power.
> L20: - **Zero runtime dependencies.** A0 Lite runs on the Python standard library.

## 星数曲线

```mermaid
xychart-beta
    title "agent0ai/a0lite 星数(近 7 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 352
    line [13, 32, 40, 177, 242, 305, 322]
```

2026-12-13 13 → 2026-12-19 322（+309）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d76795749996` · [字段定义](../../DATASET.md)*
