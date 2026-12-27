# salitronic/eda-agent

⭐ 541 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/salitronic/eda-agent) · [官网](https://salitronic.com/eda-agent) · 个人维护

**让 AI 驱动 Altium Designer 实时会话的 MCP 服务器**

MCP 服务器，使 AI 或任意 MCP 兼容客户端与打开的 Altium Designer 会话交互，KiCad 与 EasyEDA Pro 可作附加后端。通过持久 DelphiScript 桥暴露约 650 个工具，覆盖原理图、PCB、封装库、项目操作及设计审查、审计、自动布局、拼板、SPICE 仿真等；AI 实时读取并就地修改当前打开的设计。Python 实现，基于文件 IPC 与 Altium 内轮询脚本通信。README 标注为实验性，部分工具可能使 DelphiScript 引擎崩溃，建议先备份设计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Altium 后端约 650 个工具，覆盖原理图/PCB/库/项目/设计代理
- 实时连接就地编辑设计，另含浏览器审查仪表盘与 31 项设计审计
- 批量调用与 compile 缓存降低多对象编辑耗时
- 数据手册优先纪律：禁止 LLM 编造数据手册数值

## 适用场景

- 用 Claude Code 从规格书写原理图并出制造文件
- 对打开的设计做对话式设计审查与批量编辑
- 运行设计审计（Lint/DRC/网表交叉核对）

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: MCP server that lets an AI (or any MCP-compatible client) **interact with a live Altium Designer session**, with KiC
> L39: - `eda-agent` (Python, launched by your MCP client) sends commands via file-based IPC
> L47: - **~650 tools on the default Altium backend** (650+ with both registered) across application, project, library, sc

## 星数曲线

```mermaid
xychart-beta
    title "salitronic/eda-agent 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 393 --> 552
    line [406, 411, 418, 422, 429, 435, 441, 447, 454, 458, 468, 470, 475, 477, 479, 483, 487, 494, 498, 500, 505, 511, 516, 519, 527, 536, 539]
```

2026-11-28 406 → 2026-12-27 539（+133）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2c3ca8ef85e5` · [字段定义](../../DATASET.md)*
