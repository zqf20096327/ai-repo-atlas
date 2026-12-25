# aixplain/koder

⭐ 33 · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/aixplain/koder) · [官网](https://koder.aixplain.com) · 组织维护

**给开发者用的桌面与终端 AI 编程 agent，带权限控制**

aixplain 出品的 AI 编程 agent，以桌面应用（含 Koder/Design/Omni 三模式）与终端 CLI 两种形态运行在 macOS、Windows、Linux。用户用自然语言描述改动，agent 读取代码、逐行可审阅地编辑、运行测试，并以 diff 收集全部变更。机制上提供五档自主级别、秘密文件（.env）读取强制审批、Scan 安全扫描输出 SARIF、MCP/skills/AGENTS.md 扩展。模型来源包括 aixplain 托管模型、自有 API key 的 provider、通过 Ollama 或内置引擎的本地模型，以及复用已付费的 Claude/ChatGPT/Cursor 计划对应的官方 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面应用与终端 CLI 双形态，会话与设置保存在本机
- Ask first/Auto/Full 等自主级别与 .env 秘密文件强制审批
- Scan 安全扫描追踪漏洞可达路径并写 SARIF 报告
- 通过 Ollama 或内置引擎运行本地模型并按硬件建议模型

## 适用场景

- 在桌面应用里用自然语言修复 bug、补测试并逐行审阅 diff
- 在 CI 中用 koder scan --sarif 做安全扫描门禁
- 在无外网或隐私要求场景下用本地模型跑编程 agent
- 复用已有的 Claude/ChatGPT/Cursor 订阅而无需新 API key

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: Koder is an AI coding agent and assistant from aixplain for macOS, Windows and Linux. Use it in the desktop app or t
> L26: Koder is an AI coding agent: a model connected to your project through tools it can use, permissions it has to foll
> L44: |**Local models**|Run models on your own machine through Ollama or the built-in engine, with a suggested model that

## 星数曲线

```mermaid
xychart-beta
    title "aixplain/koder 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-22", "2026-12-25"]
    y-axis "stars" 32 --> 35
    line [34, 33, 33]
```

2026-11-26 34 → 2026-12-25 33（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `3c0a7ca919d8` · [字段定义](../../DATASET.md)*
