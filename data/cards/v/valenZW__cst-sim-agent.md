# valenZW/cst-sim-agent

⭐ 11 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/valenZW/cst-sim-agent) · 个人维护 · 中文 README

**把 CST 电磁仿真软件变成可对话仿真助手的 MCP agent 套件**

面向电磁仿真工程师与研究者的 MCP agent 套件，由三层构成：MCP 工具集（连接、建模、材料、端口、求解、参数扫描、VBA 执行等）、内嵌领域知识库（8 域 VBA 语法库、158 个官方示例索引、避坑清单）、以及写入前查库/执行后查消息窗口的约束 hook。知识库随使用累积经验，形成“使用→沉淀→复用”循环。要求 Windows + CST Studio Suite 2024-2026 + Python 3.10-3.13；以 MCP server 注册方式接入任意 MCP 客户端，并附带 Claude Code 插件打包。未覆盖多版本 CST 兼容性与更复杂模型的验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MCP 工具集驱动建模→材料→端口→求解→读取结果全流程
- 8 域 VBA 语法库与 158 官方示例索引的内嵌知识库
- 4 个约束 hook（pre_vba/post_vba/post_mutate/stop_check）防幻觉与静默失败
- stop_check hook 在会话收尾时将经验沉淀回知识库

## 适用场景

- 用自然语言在 CST 中完成天线建模与求解
- 参数扫描与方法切换的多方案对比仿真
- 让 agent 查询 VBA 语法库避免编造 API 调用
- 在团队内沉淀 CST 自动化经验供后续复用

## 场景标签

`编码 Agent` `科研工具` · 领域:编码与开发

## 证据(README 行号)

> L15: CST-sim-agent solves this with a three-layer design: **an MCP toolset** lets natural language drive modeling → mate
> L42: - **Windows** (CST's COM interface lives on Windows)
> L7: It works with any MCP-capable AI client (Claude Code, Cursor, Qoder, Codex, …); Claude Code plugin manifests and hoo

## 星数曲线

```mermaid
xychart-beta
    title "valenZW/cst-sim-agent 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-22"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-19 11 → 2026-12-22 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `ddc1c9d2bf6c` · [字段定义](../../DATASET.md)*
