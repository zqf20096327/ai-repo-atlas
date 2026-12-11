# chrisbray85/headless-ista

⭐ 13 · Python · NOASSERTION · 推送 2026-09-02 · [GitHub](https://github.com/chrisbray85/headless-ista) · 个人维护

**让 AI agent 无头驾驶 BMW ISTA+ 诊断的 MCP 服务器**

一个 MCP 服务器，把 Claude 等 MCP 客户端连接到车旁的 Windows 笔记本，供 agent 以文本方式读取 ISTA+ 的故障记忆与测试计划、联网查询故障码与零件号、按名称驱动 ISTA 界面控件。写操作（清码、服务功能、编程）需用户输入确认。依赖已安装可用的 ISTA+、Windows 笔记本与车辆本身；不含任何 BMW 软件。经 G20 车主实测一次充气压力故障流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 ISTA 渲染的 HTML 文档为纯文本并翻译德语，非截图 OCR
- 通过 UI Automation 按控件名点击，带 calibrate() 点击精度自检
- 所有写车操作需用户键入确认，默认只读（ISTA_MCP_ALLOW_INPUT）
- SSH/Tailscale 远程连接，输出为文本或小 JPEG，可经手机热点运行

## 适用场景

- 在车库里让手机上的 agent 代读 ISTA 故障码与测试计划
- 无人在旁的情况下远程查看车辆诊断状态
- 按带时间戳的会话日志跨周末继续诊断

## 场景标签

 · 领域:汽车诊断/AI 工具

## 证据(README 行号)

> L3: **Let an AI agent run BMW ISTA+ diagnostics for you, headlessly.** An MCP server that
> L58: MCP client (Claude Code)  ─stdio─▶  ista_mcp/server.py  ─ssh/scp over Tailscale─▶  Laptop at the car (Windows + IST
> L88: claude mcp add-json ista-garage --scope user '{

## 星数曲线

```mermaid
xychart-beta
    title "chrisbray85/headless-ista 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-04", "2026-12-09", "2026-12-11"]
    y-axis "stars" 9 --> 14
    line [10, 11, 13, 13]
```

2026-11-28 10 → 2026-12-11 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `79496c961ae1` · [字段定义](../../DATASET.md)*
