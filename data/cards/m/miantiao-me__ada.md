# miantiao-me/ada

⭐ 385 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/miantiao-me/ada) · [官网](https://ada.agi.li) · 个人维护

**终端/编辑器/CI 用的无头编码 Agent CLI**

单个 Go 二进制的无头 Agent，面向终端、编辑器与 CI 场景：可解释代码库、对比文档、修复失败测试并重跑。通过 CLI 交互，支持 Agent Client Protocol（ACP）接入编辑器，支持 MCP 连接与插件。默认允许编辑工作区文件，可用 --mode ask 先审阅改动、--read-only 只读对话；profile 机制按任务选择工具集（research/coding/tiny）。MIT 许可，提供 brew/npm/独立脚本安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Go 二进制，CLI + 原生 Agent Client Protocol（ACP）支持
- profile 按任务选择工具集：research 只读检索、coding 可编辑文件并运行命令
- 支持 MCP 连接、插件、编辑器接入与 CI 中使用
- 默认可编辑工作区文件，提供 --mode ask / --read-only 审阅模式

## 适用场景

- 在终端里让 Agent 修复失败测试并重跑验证
- 只读询问项目如何运行测试、哪些测试覆盖某功能
- 在 CI 流水线中以 CLI 方式调用 Agent
- 通过 ACP 在编辑器中接入该 Agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Ada is a headless agent for your terminal, editor and CI. Ask it to explain a codebase, compare documents or fix a f
> L33: Check the installation with `ada --version`. **Ada can edit workspace files by default.** In your project folder, r

## 星数曲线

```mermaid
xychart-beta
    title "miantiao-me/ada 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 377 --> 385
    line [378, 383, 384, 384]
```

2026-12-28 378 → 2027-01-02 384（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d9b043ae175a` · [字段定义](../../DATASET.md)*
