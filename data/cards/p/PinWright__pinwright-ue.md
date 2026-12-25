# PinWright/pinwright-ue

⭐ 21 · C++ · MIT · 推送 2026-12-23 · [GitHub](https://github.com/PinWright/pinwright-ue) · [官网](https://pinwright.com) · 组织维护

**让 AI 编码助手通过 MCP 直接操作 Unreal 编辑器的插件**

运行在 Unreal 编辑器内的插件，本地开启 MCP loopback 服务，把 Claude Code、Codex、Cursor 等已有 AI 编码助手接入编辑器，读取项目后执行蓝图/UMG/材质/Niagara 的创建与修改、关卡生成、资产检索转储、Play-In-Editor 复现与修复 bug、编译重建等。共 69 个命名空间、1,327 条操作，插件自身不要求订阅或 API key，借助用户已有的 AI 订阅工作。安装需克隆 release 到 Plugins 目录并经 C++ 编译器编译模块，仅支持 Windows/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编辑器内本地 MCP server，一键写入各 agent 的项目级 MCP 配置
- 69 个命名空间、1,327 条编辑器操作，附带 6,104 项自动化测试
- 文本配方生成网格、骨骼、动画与关卡（地形/植被/天空/精确摆放）
- Play-In-Editor 会话录制与查询，支持 agent 复现并验证 bug 修复

## 适用场景

- 用自然语言让 agent 从 mockup 搭建 UMG 界面或生成整个关卡
- 让 agent 检索全项目蓝图、批量修改变量引用并编译
- 通过 agent 自动复现 bug、修改蓝图或 C++ 并重跑验证

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Describe what you want in plain language and your AI coding assistant does it in the Unreal Editor:** builds Bluep
> L47: An editor-only Unreal Engine plugin that speaks MCP (Model Context Protocol) on a loopback port. The assistant read

## 星数曲线

```mermaid
xychart-beta
    title "PinWright/pinwright-ue 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-18", "2026-12-25"]
    y-axis "stars" 14 --> 22
    line [15, 16, 17, 19, 20, 21, 21]
```

2026-11-26 15 → 2026-12-25 21（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `deec091f0bc7` · [字段定义](../../DATASET.md)*
