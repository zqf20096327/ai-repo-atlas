# openvetta/open-vetta

⭐ 1,033 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/openvetta/open-vetta) · [官网](https://www.openvetta.com) · 组织维护 · 中文 README

**本地优先的开源桌面 AI Agent 工作区**

开源桌面 AI Agent 应用，将模型、项目文件、本地工具与可复用能力整合进一个工作区，覆盖编码、文档、数据处理、研究等任务。核心机制：本地优先（数据留在用户环境）、BYOK 接入模型（支持 OpenAI 兼容端点与 Ollama/vLLM 等本地推理）、工具调用带权限边界与可审查执行轨迹、Swarm 多 Agent 协作（queen 分派并行 worker）、技能/MCP/插件/主题扩展体系。提供 macOS/Windows/Linux 桌面端、CLI、SDK 与 iOS 测试版客户端。运行需 Bun 1.3+ 与 Node.js 20+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BYOK 接入模型：支持 OpenAI 兼容端点与 Ollama/LM Studio/vLLM 本地推理
- Swarm 多 Agent 协作：queen 自动拆分任务并行 worker，worker 独立编辑副本由 queen 合并
- Git 面板：AI 生成提交信息、按轮次审查变更、提交图管理
- Vetta Design 设计画布：生成真实 React 页面，支持多设备尺寸与版本回溯

## 适用场景

- 在本地工作区内让 Agent 完成编码、文档与数据处理任务
- 把可拆分的大任务交给 Swarm 多 Agent 并行处理
- 通过 SSH 远程主机进行远程开发并映射端口预览
- 用设计画布生成多设备 UI 与海报等视觉产出

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L31: Open Vetta brings models, project files, local tools, and reusable capabilities into one desktop workspace. Use it 
> L42: |**Bring your own models**|Connect supported providers, OpenAI-compatible endpoints, or local inference through BYO
> L45: |**Reusable workflows**|Extend the agent with skills, MCP servers, plugins, themes, knowledge, batch tasks, and aut

## 星数曲线

```mermaid
xychart-beta
    title "openvetta/open-vetta 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 496 --> 1081
    line [544, 564, 567, 599, 618, 661, 766, 800, 817, 829, 845, 864, 869, 874, 878, 879, 884, 895, 905, 907, 928, 938, 947, 989, 1033, 1033]
```

2026-12-03 544 → 2027-01-02 1,033（+489）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `72ab1cfaf2c0` · [字段定义](../../DATASET.md)*
