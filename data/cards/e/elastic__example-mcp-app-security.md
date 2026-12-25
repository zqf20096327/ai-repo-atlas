# elastic/example-mcp-app-security

⭐ 29 · TypeScript · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/elastic/example-mcp-app-security) · [官网](https://modelcontextprotocol.io/extensions/apps/overview) · 组织维护

**给 SOC 分析师提供嵌入 Claude/Cursor 的交互式安全运营仪表盘**

基于 Model Context Protocol 的 Elastic Security 参考应用，为安全运营（SOC）提供六个交互式工具：告警分诊、攻击发现、案件管理、检测规则、威胁狩猎和示例数据生成，各工具带 React 界面并在 AI 对话中内联渲染。工作流程是 LLM 调用工具后返回文本摘要加 UI，后续交互由 UI 直接调用服务端数据工具，以保持 LLM 上下文较小。连接 Elasticsearch 与 Kibana，需配置 API key 与权限；提供 .mcpb 一键安装及 Cursor、VS Code、Claude Code 等接入方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个带 React 内联界面的 SOC 工具（告警分诊/攻击发现/案件管理/检测规则/威胁狩猎/示例数据）
- MCP Apps 机制：工具返回交互式 HTML 界面渲染于 AI 对话内
- UI 直接调用服务端数据工具，控制 LLM 上下文规模
- 提供 .mcpb 一键安装包与 Claude Skills 技能文件

## 适用场景

- 在 Claude/Cursor 对话中分诊 Elastic 安全告警
- SOC 团队做攻击链关联分析与 MITRE 映射
- 管理 SOC 调查案件与检测规则调优
- 生成 ECS 攻击链示例数据用于演练

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L9: An MCP App that brings interactive blue-team security operations directly into Claude, VS Code, and other MCP-compat
> L17: This project provides six interactive security operations tools, each with a rich React-based UI that renders inlin

## 星数曲线

```mermaid
xychart-beta
    title "elastic/example-mcp-app-security 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-04", "2026-12-09", "2026-12-24", "2026-12-25"]
    y-axis "stars" 24 --> 30
    line [25, 26, 27, 28, 29, 29]
```

2026-11-26 25 → 2026-12-25 29（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `aae31cde3b14` · [字段定义](../../DATASET.md)*
