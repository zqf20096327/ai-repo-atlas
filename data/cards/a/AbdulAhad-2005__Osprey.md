# AbdulAhad-2005/Osprey

⭐ 21 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/AbdulAhad-2005/Osprey) · 个人维护

**面向授权渗透测试者的 AI 编排攻击面侦察与漏洞利用平台**

以确定性侦察/漏洞循环为基线、可选 LLM 层做判断的渗透测试框架，包含 FastAPI 后端控制面、ReAct agent 循环、交互式 CLI、Next.js Operator Console 与 MCP 网关（供 Claude、ChatGPT、Cursor 等 MCP 客户端驱动）。工具通过 docker exec 在 Kali 容器内执行或在宿主机 PATH 上运行，支持 Full Docker / Lean Docker / Fully Local 三种部署路径，LLM 通过 LiteLLM 接任意 provider。仅限授权目标使用，许可证为 AGPL v3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种部署路径：Full Docker（90+ 工具 Kali 镜像）、Lean Docker、Fully Local（SQLite）
- MCP 网关使任何 MCP 客户端可直接驱动平台
- 引擎模式可在无 LLM 情况下以确定性循环运行扫描
- Next.js 控制台提供攻击面图、findings 表与 Markdown/PDF 报告导出

## 适用场景

- 对自有或授权目标做侦察与漏洞分诊
- 通过 MCP 客户端在渗透流程中调用平台工具
- 无需 LLM 配置的纯确定性扫描模式

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: **An evidence-driven AI penetration-testing harness.**
> L53: - `platform-mcp/` — an MCP gateway so any MCP-capable AI client (Claude, ChatGPT, OpenCode, Cursor, …) can drive Os

## 星数曲线

```mermaid
xychart-beta
    title "AbdulAhad-2005/Osprey 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-12", "2026-12-30", "2026-12-31"]
    y-axis "stars" 15 --> 22
    line [16, 17, 21, 21]
```

2026-12-02 16 → 2026-12-31 21（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `19e32a2a6abc` · [字段定义](../../DATASET.md)*
