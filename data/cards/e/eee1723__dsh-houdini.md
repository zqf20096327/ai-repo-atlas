# eee1723/dsh-houdini

⭐ 129 · Python · 推送 2026-12-30 · [GitHub](https://github.com/eee1723/dsh-houdini) · 个人维护 · 中文 README

**DSH Desktop 插件：让 AI Agent 自然语言构建可编辑 Houdini 工程**

DSH-Houdini 是官方 DeepSeek Harness（DSH）Desktop 的标准插件，在 Desktop 中增加 Houdini 模式，让 Agent 在用户选择的 Houdini 现场中观察、创建、修改、检查和交付工程。覆盖程序化建模、既有工程修复、HDA 制作、渲染与模拟检查、教程重建等方向，交付原生节点网络、HIP、HDA 等可继续编辑的工程而非仅脚本。会话、模型与账户由 Desktop 管理；HOM 调用经本机 Bridge 进入 Houdini 主线程串行队列。当前仅支持 Windows x64、Houdini 21.0/22.0，仓库尚未声明许可证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 DSH Desktop 中增加 Houdini 模式，Agent 可操作真实工程现场
- 交付原生节点网络、HIP、HDA，可打开、理解并继续修改
- 独立 hython 进程路径：副本运行不接触 live 现场
- 区分执行回执、几何检查、图像传输与视觉验证等不同事实

## 适用场景

- 用自然语言搭建带参数控制节点的程序化资产
- 定位并修复既有网络中明确范围的 cook/依赖问题
- 把确认过的网络整理成可复用 HDA
- 根据本地教程重建可编辑工程并标注差异

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: DSH-Houdini 是官方 **DeepSeek Harness（DSH）Desktop** 的标准插件。它在 Desktop 中增加一个 **Houdini 模式**，让 Agent 在你明确选择的 Houdini 现场里观
> L16: 你可以用它搭建程序化资产、修复现有网络、制作 HDA 与参数界面、重建教程、检查几何或渲染结果，也可以把已保存工程的副本交给独立 `hython` 计算。最终目标是一个能打开、能理解、能继续修改的 Houdini 工程。

## 星数曲线

```mermaid
xychart-beta
    title "eee1723/dsh-houdini 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-07", "2026-12-13", "2026-12-22", "2026-12-31"]
    y-axis "stars" 124 --> 130
    line [125, 126, 127, 128, 129, 129]
```

2026-12-01 125 → 2026-12-31 129（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3ad068e2c52b` · [字段定义](../../DATASET.md)*
