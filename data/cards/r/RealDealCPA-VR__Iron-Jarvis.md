# RealDealCPA-VR/Iron-Jarvis

⭐ 74 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/RealDealCPA-VR/Iron-Jarvis) · [官网](https://www.realdealcpa.ai) · 组织维护

**本地优先的桌面 AI 控制平面：统一编排代理、模型、工具与多机**

面向 Windows/Linux 的本地优先桌面应用，把分散的编码代理（Claude Code、Codex 等）、本地/云端模型与桌面工具整合为一个系统：共享项目与记忆、客户隔离墙、浏览器与桌面程序控制、隔夜编码沙箱（Night Shift）、PDF PII 删除、带 Undo 的操作回执与测试证明。支持接入已有订阅、API key 或本机 GPU 模型，也可用内置演示模型完全离线运行。由会计师事务所内部为真实客户文档场景构建，无需注册账号或云服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个工作区驱动 Claude Code、Codex、Antigravity、Grok、Pi、OpenCode，并自带编码 harness
- Night Shift 隔夜编码在密封沙箱分支上进行，早晨带测试证明审阅，不自动合并
- 捆绑 all-MiniLM-L6-v2 本地语义模型构建可搜索的 3D 记忆图谱
- 内置 Iron-Proxy 管理多账号并支持 Ollama/LM Studio/vLLM 等本地服务器监控

## 适用场景

- 在一个桌面应用里并行使用多个编码代理并保留统一记忆
- 让 AI 在隔夜沙箱中完成编码任务，早晨带测试证明审阅分支
- 在会计师事务所等场景对客户文档做本地隔离处理与 PII 删除

## 场景标签

`编码 Agent` `推理引擎` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L19: **Iron Jarvis is the desktop layer that turns them into one system.** It gives every tool shared projects, strict c
> L31: |**🛠️ Code (`Build › Code` & `Chat › Code`)**|Run **Claude Code, Codex, Antigravity, Grok, Pi and OpenCode** side b

## 星数曲线

```mermaid
xychart-beta
    title "RealDealCPA-VR/Iron-Jarvis 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-21", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 69 --> 74
    line [70, 71, 72, 73, 73]
```

2026-12-03 70 → 2027-01-02 73（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `841449b48899` · [字段定义](../../DATASET.md)*
