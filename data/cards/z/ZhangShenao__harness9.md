# ZhangShenao/harness9

⭐ 156 · Go · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ZhangShenao/harness9) · [官网](https://zhangshenao.github.io/harness9/) · 个人维护 · 中文 README

**给 Go 开发者的嵌入式 Agent 运行时：工具、记忆、权限一模块**

一个以 Go SDK 形式提供的 Agent harness，把 ReAct 循环、工具注册、SQLite 会话持久化、长期记忆（FTS5）、规划模块、人审权限规则引擎、子 Agent 委托、MCP 接入与 OpenTelemetry 观测封装为一个可导入模块。另提供 macOS 桌面应用（Wails+React，Seatbelt 沙箱）与 HTTP/SSE server（Linux/macOS 二进制）两种运行形态。示例用确定性 ScriptedProvider，无需 API key 即可运行；接真实模型时配置 OpenAI/Anthropic 等适配器。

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

- 嵌入 Go 服务的 SDK：标准 ReAct 循环，支持阻塞 Run 与流式 RunStream
- SQLite+FTS5 长期记忆，LLM 摘要式上下文压缩（80% 阈值）
- 人审权限：规则引擎自动风险分类，仅高危操作暂停审批
- OpenTelemetry 观测导出，兼容 Langfuse/Grafana/Jaeger

## 适用场景

- 在自己的 Go 服务里内嵌一个带工具与记忆的 Agent 循环
- 本地运行带审批与沙箱的桌面 Agent 工作区
- 通过 HTTP/SSE 从任意 Web 客户端创建与取消 Agent 运行
- 自托管 AutoDev 开发闭环：规格确认后由子 Agent 编码、测试、开 PR

## 场景标签

`Agent 记忆` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: harness9 is for Go developers who want a production Agent loop inside their own service: tools, memory, and permiss
> L142: - **Standard ReAct loop** — one LLM call per turn with the full tool list; concurrent tool execution and self-heal
> L171: |**Provider**|Unified LLM interface, OpenAI/Anthropic adapters, real token usage extraction.|

## 星数曲线

```mermaid
xychart-beta
    title "ZhangShenao/harness9 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 155 --> 157
    line [156, 156]
```

2026-12-18 156 → 2026-12-19 156（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7202c5225cee` · [字段定义](../../DATASET.md)*
