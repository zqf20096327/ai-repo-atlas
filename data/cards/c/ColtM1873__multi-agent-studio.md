# ColtM1873/multi-agent-studio

⭐ 10 · Python · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/ColtM1873/multi-agent-studio) · 个人维护 · 中文 README

**Windows 本地多智能体工作台，主 agent 可接管操作 Chrome/Edge 浏览器**

基于 LangGraph Supervisor–Worker 架构的本地多智能体工作台：主 agent 拆解任务并委派给带 checkpointer 的子 agent（以工具形式暴露，可并行调度），支持 http/stdio MCP 工具接入。内置 browser_agent 驱动本机 Chrome/Edge 完成导航、点击、输入、滚动与多标签管理，面向纯文本 LLM、以增量 DOM 呈现省 token，并提供敏感信息脱敏与全局急停悬浮球。另含 pgvector 长期记忆、逐 token 流式界面、历史编辑、文件工具与 HTML 导出。经 setup.bat 一键安装打包为 exe，仅面向 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Supervisor–Worker 多智能体编排，子 agent 以工具形式暴露并可并行调度
- browser_agent 驱动本机 Chrome/Edge，增量 DOM 呈现，面向纯文本 LLM
- 敏感信息以占位符替换，真实隐私不进入模型上下文；桌面级急停悬浮球
- BGE-M3 + pgvector 语义记忆与逐 token WebSocket 流式界面

## 适用场景

- 让 agent 代为浏览网页、比对校招岗位并整理投递优先级
- 通过 MCP 工具挂载扩展子 agent 的能力边界
- 在本地接入自有 OpenAI 兼容模型跑多智能体任务
- 长期使用并备份/编辑会话历史与记忆

## 场景标签

`多智能体` `浏览器自动化` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L4: 内置浏览器接管功能的多智能体工作台
> L89: - **让主 agent 直接操作浏览器** —— 内置 `browser_agent`，主 agent 可驱动本机 Chrome/Edge 完成导航、点击、输入、拖动、滚动与多标签页管理；面向**纯文本 LLM**（无需多模态 
> L186: > A **local multi-agent workbench** built on the LangGraph General-Use Multi-Agent Framework: Supervisor–Worker or

## 星数曲线

```mermaid
xychart-beta
    title "ColtM1873/multi-agent-studio 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-20"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-18 10 → 2026-12-20 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `54beddaddf01` · [字段定义](../../DATASET.md)*
