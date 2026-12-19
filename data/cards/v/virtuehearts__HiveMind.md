# virtuehearts/HiveMind

⭐ 150 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/virtuehearts/HiveMind) · [官网](https://labs.darknet.ca/) · 个人维护

**本地优先的 agentic RAG 协议：EMU 记忆胶囊+模板化构建+签名账本**

HiveMind SEAR 是一个本地优先的 agentic RAG 系统：知识以可挂载/卸载的 EMU（Encapsulated Memory Unit）文件形式存储，模型仅作中继，只能向经审批的模板填充类型化槽位，由 Python 确定性重建源码并执行，stdout 匹配回执后经 secp256k1 签名写入 regula_core 账本。提供 Web 界面、终端模式与浏览器版（Wllama+Pyodide，无云端推理）。限制：仅十个审批模板，不支持任意代码生成；浏览器版运行时未独立审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- EMU 记忆胶囊本地检索，不经云端数据库
- 模板槽位填充+确定性源码重建+stdout 回执校验
- secp256k1 签名账本，与 CETI 家族各 chamber 跨语言互验
- 浏览器版 WebGPU/WASM 运行 Qwen3.5-0.8B，不捆绑模型权重

## 适用场景

- 本地保存可携带的 agent 知识记忆单元
- 对每次代码构建生成可验证的签名回执
- 在无云端推理的环境下运行模板化任务

## 场景标签

`RAG` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: HiveMind began in 2025 as a local-first protocol for agentic memory — portable EMUs instead of monolithic vector si
> L19: Ask for a build. The EMU drive retrieves an approved template, the model (or the deterministic planner) fills typed
> L71: HiveMind was founded in November 2025 as the **HiveMind Protocol**: a local-first, privacy-preserving architecture 

## 星数曲线

```mermaid
xychart-beta
    title "virtuehearts/HiveMind 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-18", "2026-12-19"]
    y-axis "stars" 148 --> 151
    line [149, 150, 150]
```

2026-11-20 149 → 2026-12-19 150（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `dfaeb42e3efc` · [字段定义](../../DATASET.md)*
