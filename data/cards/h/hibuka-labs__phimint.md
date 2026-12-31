# hibuka-labs/phimint

⭐ 18 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/hibuka-labs/phimint) · [官网](https://hibuka-labs.github.io/phimint/) · 组织维护 · 中文 README

**终端里的 Rust 单二进制 AI 编码 agent，读写改码自测**

用 Rust 编写的终端 AI 编码 agent：读取与编辑文件、执行命令、编辑后检查 LSP 诊断并自动修复重测；无需 Node.js 运行时，Python 仅 CodeAct 可选。面向在终端做代码工作的开发者，通过 API key 接入各家模型，支持 main/lite/advanced 三层模型配置、auto/ask/deny 审批模式、并行子 agent，以及 wasm 包/用户脚本/MCP 三种插件形式。提供预编译二进制与 brew/npm/cargo 安装途径，更新带 SHA-256 与 minisign 签名校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一 Rust 二进制，一行安装，内置更新与卸载
- 编辑后 LSP 诊断驱动的定位→修复→重测循环
- 三层模型分级（main/lite/advanced）与 auto/ask/deny 审批模式
- wasm 包、用户脚本、MCP 服务器三种插件形式，统一 manifest 与审批台账

## 适用场景

- 在终端里描述任务让 agent 读码改码直到测试通过
- 无人值守批处理任务（--no-ask-user/--red-test-guard/--throttle 开关）
- 用 phi-agent/phi-sdk crate 构建自己的 agent
- 无头服务器与 SSH 会话下通过 OSC 52 复制

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  phimint — an open-source AI coding agent that lives in your terminal
> L11: phimint is a single-binary agent for code work: it reads and edits files, runs
> L176: A one-minute step: you need an API key for any supported model provider

## 星数曲线

```mermaid
xychart-beta
    title "hibuka-labs/phimint 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-12-02 15 → 2026-12-31 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1a16723e3362` · [字段定义](../../DATASET.md)*
