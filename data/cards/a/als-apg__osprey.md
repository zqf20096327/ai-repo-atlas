# als-apg/osprey

⭐ 88 · Python · BSD-3-Clause · 推送 2026-12-22 · [GitHub](https://github.com/als-apg/osprey) · [官网](https://als-apg.github.io/osprey/) · 组织维护

**科研控制系统的代理接口与安全护栏框架**

面向科学控制系统的代理式接口框架，解决大通道命名空间的语义寻址、与控制栈的协议无关集成、设施电子日志本检索，以及每次硬件写入的强制人工审批。以 uv 安装的独立 CLI 提供，配 `osprey` 插件经引导式对话生成部署仓库，`profile.yml` 为唯一事实源，`osprey build` 渲染可运行部署。内置 EPICS、DOOCS、TANGO、Mock 连接器，Claude Code 为代理运行外壳，模型可配置。公共 API 在版本间可能变化，需固定版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次硬件写入强制人工审批与通道边界检查
- EPICS/DOOCS/TANGO/Mock 连接器内置，LabVIEW 经连接器接口接入
- 引导式技能生成部署仓库，profile.yml 为唯一事实源
- 动态分类的可扩展能力管理，缓解工具集增长的 prompt 膨胀

## 适用场景

- 为粒子加速器等大型科研设施的控制系统接入 LLM 代理
- 在硬件写入前设置强制审批与模式检测的安全门
- 跨设施电子日志本进行检索
- 为探测器/束线/加速器子系统生成定制部署仓库

## 场景标签

`科研工具` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: **An agentic interface to scientific control systems.**
> L51: - **Agent-driven orchestration** — Skills, MCP tools, and explicit dependency declarations
> L59: - **One agent, any model** — Claude Code is the agent harness, the model behind it is a

## 星数曲线

```mermaid
xychart-beta
    title "als-apg/osprey 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-21", "2026-12-23"]
    y-axis "stars" 82 --> 89
    line [83, 84, 85, 86, 87, 88, 88]
```

2026-11-24 83 → 2026-12-23 88（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `79f4e1d4adc3` · [字段定义](../../DATASET.md)*
