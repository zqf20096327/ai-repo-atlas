# xiweicheng/ai-helper

⭐ 19 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/xiweicheng/ai-helper) · [官网](https://xiweicheng.github.io/ai-helper/) · 个人维护 · 中文 README

**让大模型直接操作网页的开源浏览器插件**

Chrome/Edge 浏览器扩展，通过 ReAct 推理循环调用 46 个内置工具，使 LLM 能点击、填表、拖拽、上传文件并执行终端命令，支持 MCP 协议扩展与多智能体协作。面向需要网页自动化的用户，功能含定时任务、目标模式（独立完成度校验）、本地 RAG 知识库、本地 ONNX 语音输入、内置 Git 面板与会话管理。数据与索引保留在本地；本地文件与终端访问需可选 Agent 服务并带三级命令安全机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ReAct 循环 + 46 个内置工具直接操作网页（含 Shadow DOM / React 受控组件）
- MCP 协议扩展与多智能体子任务分派
- 本地 RAG 知识库与本地语音转写（无云 ASR）
- 目标模式：temperature-0 独立校验完成度，未达标自动修正

## 适用场景

- 一句话自动填复杂表单并上传附件
- 定时监控网页并回填结果到会话
- 导入自己的文档建立本地知识库问答
- 语音输入并逐句润色替代打字

## 场景标签

`浏览器自动化` `多智能体` `RAG` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L5: ### The open-source browser extension that lets LLMs actually operate web pages
> L21: **AI Helper product introduction** (~4 min · narrated): complete walkthrough of the ReAct reasoning loop, 46 built-
> L42: - **Bring any provider, switch in two clicks** — save multiple OpenAI-compatible provider profiles (endpoint / key 

## 星数曲线

```mermaid
xychart-beta
    title "xiweicheng/ai-helper 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-10", "2026-12-20", "2026-12-21"]
    y-axis "stars" 12 --> 20
    line [13, 14, 15, 16, 17, 19, 19]
```

2026-11-22 13 → 2026-12-21 19（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `02a7fece6b2f` · [字段定义](../../DATASET.md)*
